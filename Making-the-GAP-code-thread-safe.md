# Making the GAP code thread-safe

The code is thread-safe if can be safely executed by multiple threads at the same time. At this page we collect various guidelines, hints and examples accumulated from working on the thread-safety in the GAP library. They should be useful for preparing other GAP code (ranging from GAP packages to simple scripts) to run under HPC-GAP as well. We envisage that after making the GAP library thread-safe, it will be reasonable to expect that not too intricate existing GAP 4 code will work in a main execution thread (in this case, even if GAP will start several _user interface_ threads, the actual computation will be performed in a single thread).

## What has to be fixed?

The design of HPC-GAP already addresses many issues and takes care about the backwards compatibility. As a consequence, most of the problems will actually fall into one of the following two categories:
* Failed attempt of getting read or write access to the object
* Reading or modifying the the object when it is not safe (so one or more threads may see partially modified object).

The good news for you are that for "most of objects" (their range is deliberately vaguely outlined here, in case you're not yet familiar with the concept of _regions_) constructed by GAP these problems should be already sorted out in HPC-GAP. So if you will be interested to a question like "if I will construct the symmetric group S_3 in a thread, where it will appear? Will it be thread-local or not?", the answer will be that S_3 is an atomic component object, therefore it will be contained in the _public region_. In the following example, we may see that both S_3 and S_4 belong to the _public region_, though one of them was created in the main thread and another in the background thread using a _task_.
```
gap> G:=SymmetricGroup(3);
Sym( [ 1 .. 3 ] )
gap> RegionOf(G);
<region: public region>
gap> t:=RunTask(function() G:=SymmetricGroup(4);end);;
gap> G;
Sym( [ 1 .. 4 ] )
gap> RegionOf(G);
<region: public region>
```
However, when one creates e.g. lists or records, they will belong to the thread-local region:
```
gap> RegionOf([1,2,3]);
<region: thread region #0>
gap> RegionOf(rec(a:=1));
<region: thread region #0>
```
To be accessible by other threads, they have to be explicitly migrated to a _shared region_, _public region_ or _read-only_ region.

Global variables which hold objects in the main thread's thread-local region can be listed by reading the following code after loading GAP:
```
Filtered( NamesSystemGVars(), x -> IsBoundGlobal(x) and IsThreadLocal(ValueGlobal(x)) );
Length(last);
```
These variables may cause problems in a multithreaded environment since it is not possible to access them from
other threads, so one of the tasks is to fix this by making them _read-only_, _atomic_ or _shared_, dependently on their usage.

Note, however, that the search over `NamesSystemGVars()` is not exhaustive: for example, the following piece of code from `ffeconway.gi` used `fam!.ZCache` component to store already known primitive elements of finite fields of characteristic `p`:
```
FFECONWAY.ZNC := function(p,d)
    local   fam,  zc,  v;
    fam := FFEFamily(p);
    if not IsBound(fam!.ZCache) then
        fam!.ZCache := [];
    fi;
    zc := fam!.ZCache;
    ...
    return zc[d];
end;
```
The fact that `fam!.ZCache` was not properly shared lead to a runtime error, occurring only when another thread tries to access `fam!.ZCache`, remaining a hidden bug in a single-threaded mode. Nevertheless, the actual fix required just one line with the assignment `fam!.ZCache := []` to be changed to
```
        fam!.ZCache := MakeWriteOnceAtomic([]);
```
Such situations as above are harder to detect, but quite often they are accompanied by `!.` syntax, which is used in several thousand lines in the GAP library and in many more lines in GAP packages. Inspecting these lines systematically would point to more cases to be fixed.

Finally, beware that a package may use some global parameters which may be immutable objects e.g. booleans, integers etc. so they will belong to the public region and be accessed from any thread:
```
gap> PARAM:=1;;
gap> t:=RunTask(function() PARAM:=2;end);;
gap> PARAM;
2
```
They will not be reported by the script above, and one should check if it is safe to allow their modification from any thread or they should be made _thread-local_.

