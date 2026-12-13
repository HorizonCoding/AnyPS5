# libSceLibcInternal

## add Unknown function info

- [_Fac_tidy](../../../core/libs/prx/libSceLibcInternal/LocaleObjects.cpp) (libSceLibcInternal) - the console module was not read. The `void()` prototype, LIFO drain and exit-time hook follow Dinkumware `_Fac_tidy` in [locale0.cpp](https://github.com/microsoft/STL/blob/219514876ea86491de191ceaa88632616bbc0f19/stl/src/locale0.cpp): `_ZNSt6locale5facet9_RegisterEv` in [LocaleSupport.cpp](../../../core/libs/prx/libc/src/LocaleSupport.cpp) registers an `atexit` callback that invokes `_Fac_tidy` on exit; each registered facet is popped in reverse order, loses one reference through `_Decref`, and is deleted when non-null. Guest facet/vtable readability, reference-count writability and callback executability are validated and throw `std::invalid_argument` on invalid pointers because PS5 fault behaviour is unverified. `std::__sce_v2` facet cleanup is separate. Closes when: compared with the console module.

## change `_Fac_tidy`, `_Fail_s`

- [Additional imported names](../../../core/libs/prx/libSceLibcInternal/Export.cpp) (libSceLibcInternal) - `_Fail_s`
