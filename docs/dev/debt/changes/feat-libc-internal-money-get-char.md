# libSceLibcInternal

## add Functional

- [`std::money_get<char>` `do_get`, `_Getmfld` and vtable](../../../core/libs/prx/libc/src/MoneyGetChar.cpp) (libc, libSceLibcInternal) - not measured on the console. Follows Dinkumware `<xlocmon>` ([xlocmon](https://github.com/microsoft/STL/blob/219514876ea86491de191ceaa88632616bbc0f19/stl/inc/xlocmon)): `_ZTVSt9money_getIcSt19istreambuf_iteratorIcSt11char_traitsIcEEE` in [LocaleSupport.cpp](../../../core/libs/prx/libc/src/LocaleSupport.cpp) populates its destructor, refcount and `do_get` slots; `_Getmfld` widens `"0123456789-"` via `ctype<char>` and parses the 4-part pattern (`$`, `+`, `v`, ` `, `x`); `do_get(long double)` parses via `_Stoldx`; `do_get(string)` assigns widened digits into the guest string. Conventions come from `localeconv` until `moneypunct<char, bool>::id` is exported. Null arguments throw `std::invalid_argument`. Closes when: compared with the console module and wired to `moneypunct<char, bool>::id`.

## remove [_ZNKSt9money_getIcSt19istreambuf_iteratorIcSt11char_traitsIcEEE6do_getES3_S3_bRSt8ios_baseRNSt5_IosbIiE8_IostateERSs]

## remove [_ZNKSt9money_getIcSt19istreambuf_iteratorIcSt11char_traitsIcEEE6do_getES3_S3_bRSt8ios_baseRNSt5_IosbIiE8_IostateERe]

## remove [_ZNKSt9money_getIcSt19istreambuf_iteratorIcSt11char_traitsIcEEE8_GetmfldERS3_S5_bRSt8ios_basePc]
