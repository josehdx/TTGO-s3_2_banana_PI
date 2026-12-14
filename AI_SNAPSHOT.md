# TTGO-s3_2_banana_PI — Project Snapshot (stack=Arduino / PlatformIO, mode=sliced)

## Project Overview & Stack Summary

- **Repository:** `TTGO-s3_2_banana_PI`
- **Detected Stack:** `Arduino / PlatformIO` (`arduino`)
- **Tracked/Text Files Scanned:** `446` files (1749.5 KB excluding build/cache/binary/secrets)
- **Top File Types:** `.c` (172), `.h` (113), `.s` (92), `.cpp` (20), `(no ext)` (13), `.rst` (7), `.md` (5), `.txt` (5)

## Git Status, Recent Commits & Redacted Env
```

-- git log -n 8 --oneline --
0971e7a USB FW update
c3b2f43 USB FW update
297141d stable release
57fc4e9 xtensa improvement
0ed5775 xtensa improvement
176f664 xtensa improvement
ff7502d stress test
8336c5b BT decoupled
```

## Project File Tree (Filtered)
```
  .gitignore                                                        130 bytes
  partitions.csv                                                    304 bytes
  platformio.ini                                                   2740 bytes
  .continue/mcpServers/new-mcp-server.yaml                          160 bytes
  include/README                                                   1264 bytes
  include/tft_setup.h                                               642 bytes
  lib/README                                                       1054 bytes
  lib/esp-dsp/.codespellrc                                          115 bytes
  lib/esp-dsp/.gitignore                                            763 bytes
  lib/esp-dsp/.gitlab-ci.yml                                      10619 bytes
  lib/esp-dsp/.pre-commit-config.yaml                               869 bytes
  lib/esp-dsp/CHANGELOG.md                                         4096 bytes
  lib/esp-dsp/CMakeLists.txt                                      13813 bytes
  lib/esp-dsp/CONTRIBUTING.md                                      3329 bytes
  lib/esp-dsp/Kconfig                                              1460 bytes
  lib/esp-dsp/LICENSE                                             11358 bytes
  lib/esp-dsp/README.md                                            5024 bytes
  lib/esp-dsp/build_all.sh                                         2751 bytes
  lib/esp-dsp/component.mk                                         3325 bytes
  lib/esp-dsp/idf_component.yml                                     638 bytes
  lib/esp-dsp/docs/Doxyfile                                        3974 bytes
  lib/esp-dsp/docs/build_bm_table.py                               5585 bytes
  lib/esp-dsp/docs/conf_common.py                                  1168 bytes
  lib/esp-dsp/docs/esp-dsp-benchmarks_template.rst                  661 bytes
  lib/esp-dsp/docs/esp_bm_results.csv                             14250 bytes
  lib/esp-dsp/docs/issue_template.md                               3404 bytes
  lib/esp-dsp/docs/requirements.txt                                 152 bytes
  lib/esp-dsp/docs/utils.sh                                         531 bytes
  lib/esp-dsp/docs/_static/404-page__en.svg                       22431 bytes
  lib/esp-dsp/docs/_static/esp-dsp_docs_versions.js                 371 bytes
  lib/esp-dsp/docs/en/conf.py                                       778 bytes
  lib/esp-dsp/docs/en/esp-dsp-apis.rst                             3072 bytes
  lib/esp-dsp/docs/en/esp-dsp-applications.rst                      907 bytes
  lib/esp-dsp/docs/en/esp-dsp-benchmarks.rst                      19080 bytes
  lib/esp-dsp/docs/en/esp-dsp-examples.rst                         5353 bytes
  lib/esp-dsp/docs/en/esp-dsp-library.rst                          3329 bytes
  lib/esp-dsp/docs/en/index.rst                                     798 bytes
  lib/esp-dsp/modules/common/include/dsp_common.h                  2321 bytes
  lib/esp-dsp/modules/common/include/dsp_err.h                      752 bytes
  lib/esp-dsp/modules/common/include/dsp_err_codes.h               1228 bytes
  lib/esp-dsp/modules/common/include/dsp_platform.h                1002 bytes
  lib/esp-dsp/modules/common/include/dsp_tests.h                   1410 bytes
  lib/esp-dsp/modules/common/include/dsp_types.h                    938 bytes
  lib/esp-dsp/modules/common/include/esp_dsp.h                     1471 bytes
  lib/esp-dsp/modules/common/include_sim/esp_attr.h                 756 bytes
  lib/esp-dsp/modules/common/include_sim/esp_err.h                  879 bytes
  lib/esp-dsp/modules/common/include_sim/esp_log.h                  791 bytes
  lib/esp-dsp/modules/common/include_sim/sdkconfig.h                 69 bytes
  lib/esp-dsp/modules/common/misc/aes3_tie_log.c                   5459 bytes
  lib/esp-dsp/modules/common/misc/dsps_pwroftwo.cpp                 890 bytes
  lib/esp-dsp/modules/conv/float/dspi_conv_f32_ansi.c              8165 bytes
  lib/esp-dsp/modules/conv/float/dsps_ccorr_f32_ae32.S             3715 bytes
  lib/esp-dsp/modules/conv/float/dsps_ccorr_f32_ansi.c             2366 bytes
  lib/esp-dsp/modules/conv/float/dsps_conv_f32_ae32.S              3716 bytes
  lib/esp-dsp/modules/conv/float/dsps_conv_f32_ansi.c              2306 bytes
  lib/esp-dsp/modules/conv/float/dsps_conv_f32_m_ae32.S            1309 bytes
  lib/esp-dsp/modules/conv/float/dsps_corr_f32_ae32.S              2238 bytes
  lib/esp-dsp/modules/conv/float/dsps_corr_f32_ansi.c              1314 bytes
  lib/esp-dsp/modules/conv/include/dspi_conv.h                     1558 bytes
  lib/esp-dsp/modules/conv/include/dsps_ccorr.h                    2033 bytes
  lib/esp-dsp/modules/conv/include/dsps_conv.h                     1887 bytes
  lib/esp-dsp/modules/conv/include/dsps_conv_platform.h             415 bytes
  lib/esp-dsp/modules/conv/include/dsps_corr.h                     1968 bytes
  lib/esp-dsp/modules/conv/test/test_dspi_conv_f32_ansi.c          4544 bytes
  lib/esp-dsp/modules/conv/test/test_dsps_ccorr_f32_ae32.c         2500 bytes
  lib/esp-dsp/modules/conv/test/test_dsps_ccorr_f32_ansi.c         3512 bytes
  lib/esp-dsp/modules/conv/test/test_dsps_conv_f32_ae32.c          5077 bytes
  lib/esp-dsp/modules/conv/test/test_dsps_conv_f32_ansi.c          4943 bytes
  lib/esp-dsp/modules/conv/test/test_dsps_corr_f32_ae32.c          2490 bytes
  lib/esp-dsp/modules/conv/test/test_dsps_corr_f32_ansi.c          2393 bytes
  lib/esp-dsp/modules/dct/float/dsps_dct_f32.c                     3219 bytes
  lib/esp-dsp/modules/dct/float/dsps_dctiv_f32.c                   3228 bytes
  lib/esp-dsp/modules/dct/float/dsps_dstiv_f32.c                   3167 bytes
  lib/esp-dsp/modules/dct/include/dsps_dct.h                       4593 bytes
  lib/esp-dsp/modules/dct/test/test_dsps_dct_f32.c                 5122 bytes
  lib/esp-dsp/modules/dotprod/fixed/dspi_dotprod_off_s16_aes3.S    16956 bytes
  lib/esp-dsp/modules/dotprod/fixed/dspi_dotprod_off_s16_ansi.c     1839 bytes
  lib/esp-dsp/modules/dotprod/fixed/dspi_dotprod_off_s16_arp4.S     2928 bytes
  lib/esp-dsp/modules/dotprod/fixed/dspi_dotprod_off_s8_aes3.S    17082 bytes
  lib/esp-dsp/modules/dotprod/fixed/dspi_dotprod_off_s8_ansi.c     1832 bytes
  lib/esp-dsp/modules/dotprod/fixed/dspi_dotprod_off_s8_arp4.S     2851 bytes
  lib/esp-dsp/modules/dotprod/fixed/dspi_dotprod_off_u16_aes3.S    17637 bytes
  lib/esp-dsp/modules/dotprod/fixed/dspi_dotprod_off_u16_ansi.c     1845 bytes
  lib/esp-dsp/modules/dotprod/fixed/dspi_dotprod_off_u16_arp4.S     2937 bytes
  lib/esp-dsp/modules/dotprod/fixed/dspi_dotprod_off_u8_aes3.S    17039 bytes
  lib/esp-dsp/modules/dotprod/fixed/dspi_dotprod_off_u8_ansi.c     1838 bytes
  lib/esp-dsp/modules/dotprod/fixed/dspi_dotprod_off_u8_arp4.S     2828 bytes
  lib/esp-dsp/modules/dotprod/fixed/dspi_dotprod_s16_aes3.S       14933 bytes
  lib/esp-dsp/modules/dotprod/fixed/dspi_dotprod_s16_ansi.c        1799 bytes
  lib/esp-dsp/modules/dotprod/fixed/dspi_dotprod_s16_arp4.S        2713 bytes
  lib/esp-dsp/modules/dotprod/fixed/dspi_dotprod_s8_aes3.S        14880 bytes
  lib/esp-dsp/modules/dotprod/fixed/dspi_dotprod_s8_ansi.c         1793 bytes
  lib/esp-dsp/modules/dotprod/fixed/dspi_dotprod_s8_arp4.S         2649 bytes
  lib/esp-dsp/modules/dotprod/fixed/dspi_dotprod_u16_aes3.S       14668 bytes
  lib/esp-dsp/modules/dotprod/fixed/dspi_dotprod_u16_ansi.c        1804 bytes
  lib/esp-dsp/modules/dotprod/fixed/dspi_dotprod_u16_arp4.S        2718 bytes
  lib/esp-dsp/modules/dotprod/fixed/dspi_dotprod_u8_aes3.S        14763 bytes
  lib/esp-dsp/modules/dotprod/fixed/dspi_dotprod_u8_ansi.c         1798 bytes
  lib/esp-dsp/modules/dotprod/fixed/dspi_dotprod_u8_arp4.S         2626 bytes
  lib/esp-dsp/modules/dotprod/fixed/dsps_dotprod_s16_ae32.S        1893 bytes
  lib/esp-dsp/modules/dotprod/fixed/dsps_dotprod_s16_ansi.c        1143 bytes
  lib/esp-dsp/modules/dotprod/fixed/dsps_dotprod_s16_arp4.S        2214 bytes
  lib/esp-dsp/modules/dotprod/fixed/dsps_dotprod_s16_m_ae32.S      3555 bytes
  lib/esp-dsp/modules/dotprod/fixed/dsps_dp_s8_aes3.S              1862 bytes
  lib/esp-dsp/modules/dotprod/fixed/dsps_dp_s8_ansi.c               274 bytes
  lib/esp-dsp/modules/dotprod/float/dspi_dotprod_f32_ansi.c        1688 bytes
  lib/esp-dsp/modules/dotprod/float/dspi_dotprod_off_f32_ansi.c     1717 bytes
  lib/esp-dsp/modules/dotprod/float/dsps_dotprod_f32_ae32.S        1732 bytes
  lib/esp-dsp/modules/dotprod/float/dsps_dotprod_f32_aes3.S        2242 bytes
  lib/esp-dsp/modules/dotprod/float/dsps_dotprod_f32_ansi.c         875 bytes
  lib/esp-dsp/modules/dotprod/float/dsps_dotprod_f32_arp4.S        1926 bytes
  lib/esp-dsp/modules/dotprod/float/dsps_dotprod_f32_m_ae32.S      1440 bytes
  lib/esp-dsp/modules/dotprod/float/dsps_dotprode_f32_ae32.S       1719 bytes
  lib/esp-dsp/modules/dotprod/float/dsps_dotprode_f32_ansi.c        914 bytes
  lib/esp-dsp/modules/dotprod/float/dsps_dotprode_f32_arp4.S       1942 bytes
  lib/esp-dsp/modules/dotprod/float/dsps_dotprode_f32_m_ae32.S     1387 bytes
  lib/esp-dsp/modules/dotprod/include/dspi_dotprod.h               9676 bytes
  lib/esp-dsp/modules/dotprod/include/dspi_dotprod_platform.h       500 bytes
  lib/esp-dsp/modules/dotprod/include/dsps_dotprod.h               6023 bytes
  lib/esp-dsp/modules/dotprod/include/dsps_dotprod_platform.h       906 bytes
  lib/esp-dsp/modules/dotprod/test/test_dotprod_f32.c              4982 bytes
  lib/esp-dsp/modules/dotprod/test/test_dotprod_s16.c              6784 bytes
  lib/esp-dsp/modules/dotprod/test/test_dotprode_f32.c             4907 bytes
  lib/esp-dsp/modules/dotprod/test/test_dspi_dotprod_f32_ansi.c     2316 bytes
  lib/esp-dsp/modules/dotprod/test/test_dspi_dotprod_off_f32_ansi.c     2396 bytes
  lib/esp-dsp/modules/dotprod/test/test_dspi_dotprod_off_s16_aes3.c     4480 bytes
  lib/esp-dsp/modules/dotprod/test/test_dspi_dotprod_off_s16_ansi.c     2452 bytes
  lib/esp-dsp/modules/dotprod/test/test_dspi_dotprod_off_s8_aes3.c     5231 bytes
  lib/esp-dsp/modules/dotprod/test/test_dspi_dotprod_off_s8_ansi.c     2448 bytes
  lib/esp-dsp/modules/dotprod/test/test_dspi_dotprod_off_u16_aes3.c     4495 bytes
  lib/esp-dsp/modules/dotprod/test/test_dspi_dotprod_off_u16_ansi.c     2485 bytes
  lib/esp-dsp/modules/dotprod/test/test_dspi_dotprod_off_u8_aes3.c     5246 bytes
  lib/esp-dsp/modules/dotprod/test/test_dspi_dotprod_off_u8_ansi.c     2461 bytes
  lib/esp-dsp/modules/dotprod/test/test_dspi_dotprod_s16_aes3.c     4332 bytes
  lib/esp-dsp/modules/dotprod/test/test_dspi_dotprod_s16_ansi.c     2371 bytes
  lib/esp-dsp/modules/dotprod/test/test_dspi_dotprod_s8_aes3.c     5051 bytes
  lib/esp-dsp/modules/dotprod/test/test_dspi_dotprod_s8_ansi.c     2327 bytes
  lib/esp-dsp/modules/dotprod/test/test_dspi_dotprod_u16_aes3.c     4348 bytes
  lib/esp-dsp/modules/dotprod/test/test_dspi_dotprod_u16_ansi.c     2383 bytes
  lib/esp-dsp/modules/dotprod/test/test_dspi_dotprod_u8_aes3.c     5068 bytes
  lib/esp-dsp/modules/dotprod/test/test_dspi_dotprod_u8_ansi.c     2339 bytes
  lib/esp-dsp/modules/dotprod/test/test_dsps_dp_s8_aexx.c          2724 bytes
  lib/esp-dsp/modules/dotprod/test/test_dsps_dp_s8_ansi.c          2483 bytes
  lib/esp-dsp/modules/fft/fixed/dsps_fft2r_sc16_ae32.S             6273 bytes
  lib/esp-dsp/modules/fft/fixed/dsps_fft2r_sc16_aes3.S             5878 bytes
  lib/esp-dsp/modules/fft/fixed/dsps_fft2r_sc16_ansi.c             9426 bytes
  lib/esp-dsp/modules/fft/fixed/dsps_fft2r_sc16_arp4.S             4483 bytes
  lib/esp-dsp/modules/fft/float/dsps_bit_rev_lookup_fc32_aes3.S     1699 bytes
  lib/esp-dsp/modules/fft/float/dsps_fft2r_bitrev_tables_fc32.c    55509 bytes
  lib/esp-dsp/modules/fft/float/dsps_fft2r_fc32_ae32.c             3893 bytes
  lib/esp-dsp/modules/fft/float/dsps_fft2r_fc32_ae32_.S            3678 bytes
  lib/esp-dsp/modules/fft/float/dsps_fft2r_fc32_aes3_.S            3655 bytes
  lib/esp-dsp/modules/fft/float/dsps_fft2r_fc32_ansi.c            10335 bytes
  lib/esp-dsp/modules/fft/float/dsps_fft2r_fc32_arp4.S             3118 bytes
  lib/esp-dsp/modules/fft/float/dsps_fft4r_bitrev_tables_fc32.c    38087 bytes
  lib/esp-dsp/modules/fft/float/dsps_fft4r_fc32_ae32.c             5978 bytes
  lib/esp-dsp/modules/fft/float/dsps_fft4r_fc32_ae32_.S            7631 bytes
  lib/esp-dsp/modules/fft/float/dsps_fft4r_fc32_aes3_.S            7652 bytes
  lib/esp-dsp/modules/fft/float/dsps_fft4r_fc32_ansi.c            10216 bytes
  lib/esp-dsp/modules/fft/float/dsps_fft4r_fc32_arp4.S             6414 bytes
  lib/esp-dsp/modules/fft/include/dsps_fft2r.h                     9572 bytes
  lib/esp-dsp/modules/fft/include/dsps_fft2r_platform.h             947 bytes
  lib/esp-dsp/modules/fft/include/dsps_fft4r.h                     7462 bytes
  lib/esp-dsp/modules/fft/include/dsps_fft4r_platform.h            1191 bytes
  lib/esp-dsp/modules/fft/include/dsps_fft_tables.h                2909 bytes
  lib/esp-dsp/modules/fft/test/test_dsps_fft2r_fc32_ae32.c         4875 bytes
  lib/esp-dsp/modules/fft/test/test_dsps_fft2r_fc32_ansi.c         3849 bytes
  lib/esp-dsp/modules/fft/test/test_dsps_fft2r_sc16_ae32.c         6604 bytes
  lib/esp-dsp/modules/fft/test/test_dsps_fft2r_sc16_ansi.c         4270 bytes
  lib/esp-dsp/modules/fft/test/test_dsps_fft4r_fc32_ae32.c         5779 bytes
  lib/esp-dsp/modules/fft/test/test_dsps_fft4r_fc32_ansi.c         6848 bytes
  lib/esp-dsp/modules/fft/test_sim/Makefile                        1771 bytes
  lib/esp-dsp/modules/fft/test_sim/main.c                           218 bytes
  lib/esp-dsp/modules/fft/test_sim/test_fft2r.c                    1931 bytes
  lib/esp-dsp/modules/fir/fixed/dsps_fir_s16_m_ae32.S              3489 bytes
  lib/esp-dsp/modules/fir/fixed/dsps_fird_init_s16.c               5299 bytes
  lib/esp-dsp/modules/fir/fixed/dsps_fird_s16_ae32.S               6600 bytes
  lib/esp-dsp/modules/fir/fixed/dsps_fird_s16_aes3.S              72710 bytes
  lib/esp-dsp/modules/fir/fixed/dsps_fird_s16_ansi.c               1604 bytes
  lib/esp-dsp/modules/fir/fixed/dsps_fird_s16_arp4.S               4673 bytes
  lib/esp-dsp/modules/fir/fixed/dsps_firmr_init_s16.c              1854 bytes
  lib/esp-dsp/modules/fir/fixed/dsps_firmr_s16_ansi.c              1640 bytes
  lib/esp-dsp/modules/fir/float/dsps_fir_f32_ae32.S                2795 bytes
  lib/esp-dsp/modules/fir/float/dsps_fir_f32_aes3.S                7701 bytes
  lib/esp-dsp/modules/fir/float/dsps_fir_f32_ansi.c                1242 bytes
  lib/esp-dsp/modules/fir/float/dsps_fir_init_f32.c                1963 bytes
  lib/esp-dsp/modules/fir/float/dsps_fird_f32_ae32.S               2931 bytes
  lib/esp-dsp/modules/fir/float/dsps_fird_f32_aes3.S               8708 bytes
  lib/esp-dsp/modules/fir/float/dsps_fird_f32_ansi.c               1320 bytes
  lib/esp-dsp/modules/fir/float/dsps_fird_f32_arp4.S               2983 bytes
  lib/esp-dsp/modules/fir/float/dsps_fird_init_f32.c               1469 bytes
  lib/esp-dsp/modules/fir/float/dsps_firmr_f32_ansi.c              1102 bytes
  lib/esp-dsp/modules/fir/float/dsps_firmr_init_f32.c              1557 bytes
  lib/esp-dsp/modules/fir/include/dsps_fir.h                      14480 bytes
  lib/esp-dsp/modules/fir/include/dsps_fir_platform.h              1033 bytes
  lib/esp-dsp/modules/fir/include/dsps_resampler.h                 5099 bytes
  lib/esp-dsp/modules/fir/resampler/dsps_resampler_mr.c            2784 bytes
  lib/esp-dsp/modules/fir/resampler/dsps_resampler_ph.c            2057 bytes
  lib/esp-dsp/modules/fir/test/test_dsps_fir_f32_ae32.c            3697 bytes
  lib/esp-dsp/modules/fir/test/test_dsps_fir_f32_ansi.c            3312 bytes
  lib/esp-dsp/modules/fir/test/test_dsps_fird_f32_ae32.c           3485 bytes
  lib/esp-dsp/modules/fir/test/test_dsps_fird_f32_ansi.c           2878 bytes
  lib/esp-dsp/modules/fir/test/test_dsps_fird_s16_ae32.c          13508 bytes
  lib/esp-dsp/modules/fir/test/test_dsps_fird_s16_ansi.c           9383 bytes
  lib/esp-dsp/modules/fir/test/test_dsps_firmr_f32_ansi.c          2631 bytes
  lib/esp-dsp/modules/fir/test/test_dsps_firmr_s16_ansi.c          9230 bytes
  lib/esp-dsp/modules/fir/test/test_dsps_resampler_mr_f32.c        2253 bytes
  lib/esp-dsp/modules/fir/test/test_dsps_resampler_ph_f32.c        3325 bytes
  lib/esp-dsp/modules/fir/test_sim/Makefile                        1577 bytes
  lib/esp-dsp/modules/fir/test_sim/main.c                           175 bytes
  lib/esp-dsp/modules/fir/test_sim/test_fir.c                       993 bytes
  lib/esp-dsp/modules/iir/biquad/dsps_biquad_f32_ae32.S            2309 bytes
  lib/esp-dsp/modules/iir/biquad/dsps_biquad_f32_aes3.S            2417 bytes
  lib/esp-dsp/modules/iir/biquad/dsps_biquad_f32_ansi.c             984 bytes
  lib/esp-dsp/modules/iir/biquad/dsps_biquad_f32_arp4.S            2625 bytes
  lib/esp-dsp/modules/iir/biquad/dsps_biquad_gen_f32.c             7000 bytes
  lib/esp-dsp/modules/iir/biquad/dsps_biquad_sf32_ae32.S           2814 bytes
  lib/esp-dsp/modules/iir/biquad/dsps_biquad_sf32_ansi.c           1184 bytes
  lib/esp-dsp/modules/iir/biquad/dsps_biquad_sf32_arp4.S           3677 bytes
  lib/esp-dsp/modules/iir/include/dsps_biquad.h                    3660 bytes
  lib/esp-dsp/modules/iir/include/dsps_biquad_gen.h                7349 bytes
  lib/esp-dsp/modules/iir/include/dsps_biquad_platform.h            724 bytes
  lib/esp-dsp/modules/iir/test/test_bq_f32_ae32.c                  3210 bytes
  lib/esp-dsp/modules/iir/test/test_bq_f32_ansi.c                  2134 bytes
  lib/esp-dsp/modules/iir/test/test_bq_sf32_ae32.c                 3269 bytes
  lib/esp-dsp/modules/iir/test/test_bq_sf32_ansi.c                 3192 bytes
  lib/esp-dsp/modules/iir/test_sim/Makefile                        1560 bytes
  lib/esp-dsp/modules/iir/test_sim/main.c                           189 bytes
  lib/esp-dsp/modules/iir/test_sim/test_iir_biquad.c               1462 bytes
  lib/esp-dsp/modules/kalman/ekf/CMakeLists.txt                     104 bytes
  lib/esp-dsp/modules/kalman/ekf/common/ekf.cpp                   12147 bytes
  lib/esp-dsp/modules/kalman/ekf/include/ekf.h                     6792 bytes
  lib/esp-dsp/modules/kalman/ekf_imu13states/ekf_imu13states.cpp     9241 bytes
  lib/esp-dsp/modules/kalman/ekf_imu13states/docs/README.md        2649 bytes
  lib/esp-dsp/modules/kalman/ekf_imu13states/include/ekf_imu13states.h     3810 bytes
  lib/esp-dsp/modules/kalman/ekf_imu13states/test/test_ekf_imu13states.cpp     2643 bytes
  lib/esp-dsp/modules/math/add/fixed/dsps_add_s16_ae32.S           2494 bytes
  lib/esp-dsp/modules/math/add/fixed/dsps_add_s16_aes3.S           3232 bytes
  lib/esp-dsp/modules/math/add/fixed/dsps_add_s16_ansi.c            717 bytes
  lib/esp-dsp/modules/math/add/fixed/dsps_add_s8_aes3.S            2962 bytes
  lib/esp-dsp/modules/math/add/fixed/dsps_add_s8_ansi.c             707 bytes
  lib/esp-dsp/modules/math/add/float/dsps_add_f32_ae32.S           2053 bytes
  lib/esp-dsp/modules/math/add/float/dsps_add_f32_ansi.c           1141 bytes
  lib/esp-dsp/modules/math/add/include/dsps_add.h                  3149 bytes
  lib/esp-dsp/modules/math/add/include/dsps_add_platform.h          637 bytes
  lib/esp-dsp/modules/math/add/test/test_dsps_add_f32_ansi.c       1885 bytes
  lib/esp-dsp/modules/math/add/test/test_dsps_add_s16_ae32.c       1341 bytes
  lib/esp-dsp/modules/math/add/test/test_dsps_add_s16_aes3.c       1536 bytes
  lib/esp-dsp/modules/math/add/test/test_dsps_add_s16_ansi.c       1200 bytes
  lib/esp-dsp/modules/math/add/test/test_dsps_add_s8_aes3.c        1525 bytes
  ... (196 additional files omitted from tree)
```

## Source & Config Snapshot (15/312 files, mode=sliced)
### `platformio.ini` (2740 bytes, 103 lines)
```ini
    1: [platformio]
    2: default_envs = bpi-leaf-s3
    3: 
    4: [env:bpi-leaf-s3]
    5: platform = https://github.com/pioarduino/platform-espressif32/releases/download/55.03.39/platform-espressif32.zip
    6: board = esp32-s3-devkitc-1
    7: framework = arduino
    8: monitor_speed = 115200
    9: monitor_dtr = 0
   10: monitor_rts = 0
   11: 
   12: board_upload.flash_size = 8MB
   13: board_build.partitions = partitions.csv
   14: 
   15: board_build.f_cpu = 240000000L
   16: board_build.f_flash = 80000000L
   17: board_build.psram_freq = 80m
   18: board_build.psram_type = qspi
   19: board_build.flash_mode = qio
   20: board_build.arduino.memory_type = qio_qspi
   21: 
   22: lib_deps = 
   23: 	https://github.com/tttapa/Control-Surface.git#2.1.2
   24: 	h2zero/NimBLE-Arduino
   25: 	
   26: 
   27: build_flags = 
   28: 	-D TARGET_BANANA
   29: 	-D CS_USE_NIMBLE=1
   30: 	;-D FW_MODE_KNOBS_ONLY=1
   31: 	-D FW_MODE_HYBRID=1
   32: 	-DBOARD_HAS_PSRAM
   33: 	-D ARDUINO_USB_MODE=0          ; Enables TinyUSB hardware stack for USB MIDI
   34: 	-D ARDUINO_USB_CDC_ON_BOOT=1    ; Enables Serial output via native USB
   35: 	-D CORE_DEBUG_LEVEL=0
   36: 	-D USB_MANUFACTURER="\"BananaPi\""
   37: 	-D USB_PRODUCT="\"MultiFX_Controller\""
   38: 	-ffast-math
   39: 	-ftree-vectorize
   40: 	-fsingle-precision-constant
   41: 	-O3
   42: 	-I lib/esp-dsp/modules/fft/include
   43: 	-I lib/esp-dsp/modules/common/include
   44: 	-I lib/esp-dsp/modules/math/include
   45: 	-I lib/esp-dsp/modules/wind/include
   46: 	-I lib/esp-dsp/modules/iir/include
   47: 
   48: [env:lilygo-t-display-s3]
   49: platform = https://github.com/pioarduino/platform-espressif32/releases/download/55.03.39/platform-espressif32.zip
   50: board = lilygo-t-display-s3
   51: framework = arduino
   52: monitor_speed = 115200
   53: monitor_dtr = 0
   54: monitor_rts = 0
   55: 
   56: board_upload.flash_size = 8MB
   57: board_build.partitions = partitions.csv
   58: 
   59: board_build.f_cpu = 240000000L
   60: board_build.f_flash = 80000000L
   61: board_build.psram_freq = 120m
   62: board_build.psram_type = opi
   63: board_build.flash_mode = qio
   64: board_build.arduino.memory_type = qio_opi
   65: 
   66: lib_deps = 
   67: 	https://github.com/tttapa/Control-Surface.git#2.1.2
   68: 	bodmer/TFT_eSPI@^2.5.43
   69: 	h2zero/NimBLE-Arduino
   70: 	
   71: 
   72: build_unflags = 
   73:     -Os
   74: build_flags = 
   75: 	-D TARGET_LILYGO
   76: 	-D FW_MODE_HYBRID=1
   77: 	;-D FW_MODE_KNOBS_ONLY=1
   78: 	-O3
   79: 	-D CS_USE_NIMBLE=1
   80: 	-ffast-math
   81: 	-ftree-vectorize
   82: 	-DBOARD_HAS_PSRAM
   83: 	-D ARDUINO_USB_MODE=0 
   84: 	-D CONFIG_SPIRAM_SPEED_120M=1
   85: 	-D CONFIG_SPIRAM_MODE_OCT=1
   86: 	-D CONFIG_FREERTOS_HZ=1000
   87: 	-D CORE_DEBUG_LEVEL=0
   88: 	-D ARDUINO_USB_CDC_ON_BOOT=1
   89: 	-D USB_MANUFACTURER="\"TTGO\""
   90: 	-D USB_PRODUCT="\"TTGO\""
   91: 	-D CONFIG_ESP32S3_DATA_CACHE_LINE_64B=y
   92: 	-D CONFIG_ESP32S3_INSTRUCTION_CACHE_LINE_64B=y
   93: 	-D CONFIG_ESP32S3_INSTRUCTION_CACHE_SIZE_32KB=y
   94: 	-I lib/esp-dsp/modules/fft/include
   95: 	-I lib/esp-dsp/modules/common/include
   96: 	-I lib/esp-dsp/modules/math/include
   97: 	-I lib/esp-dsp/modules/wind/include
   98: 	-I lib/esp-dsp/modules/iir/include
   99: 	-D CONFIG_PM_ENABLE=1
  100: 	-D CONFIG_PM_DFS_INIT_AUTO=1
  101: 	-fsingle-precision-constant
  102: 	-D USER_SETUP_LOADED=1
  103: 	-include include/tft_setup.h
```

### `include/tft_setup.h` (642 bytes, 36 lines)
```cpp
    1: #pragma once
    2: 
    3: // --- T-Display-S3 Parallel 8-Bit Configuration ---
    4: #define ST7789_DRIVER
    5: #define INIT_SEQUENCE_3
    6: #define CGRAM_OFFSET
    7: #define TFT_RGB_ORDER TFT_BGR
    8: #define TFT_INVERSION_ON
    9: #define TFT_PARALLEL_8_BIT
   10: 
   11: #define TFT_WIDTH  170
   12: #define TFT_HEIGHT 320
   13: 
   14: #define TFT_CS   6
   15: #define TFT_DC   7
   16: #define TFT_RST  5
   17: #define TFT_WR   8
   18: #define TFT_RD   9
   19: 
   20: #define TFT_D0   39
   21: #define TFT_D1   40
   22: #define TFT_D2   41
   23: #define TFT_D3   42
   24: #define TFT_D4   45
   25: #define TFT_D5   46
   26: #define TFT_D6   47
   27: #define TFT_D7   48
   28: 
   29: //#define TFT_BL   38
   30: //#define TFT_BACKLIGHT_ON 1
   31: 
   32: #undef TFT_BL
   33: #define TFT_BL 38
   34: 
   35: #define LOAD_GLCD
   36: #define LOAD_FONT2
```

### `lib/esp-dsp/CHANGELOG.md` (4096 bytes, 193 lines)
```markdown
    1: # Esp-dsp Changelog
    2: 
    3: All notable changes to this project will be documented in this file.
    4: 
    5: The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
    6: and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).
    7: 
    8: ## [1.8.2] 2026-05-11
    9: ### Fixed
   10: - Row dot product calculation for int8
   11: 
   12: ## [1.8.1] 2026-04-19
   13: ### Added
   14: - Row dot product calculation for int8
   15: - Matrix with int8 vector multiplication
   16: 
   17: 
   18: ## [1.8.0] 2026-04-07
   19: ### Added
   20: - Support for esp32s31
   21: 
   22: ## [1.7.1] 2026-03-06
   23: ### Added
   24: - Spell check
   25: 
   26: ### Fixed
   27: - Fix for build EKF with IDF 6.0
   28: - Update ranges in tests to pass for target linux
   29: - Bugfix fird f32 for esp32s3
   30: 
   31: ## [1.7.0] 2025-06-15
   32: ### Added
   33: - Multirate FIR filter
   34: - Resampler based on Multirate FIR  
   35: 
   36: ## [1.6.3] 2025-05-19
   37: ### Fixed
   38: - FFT2R test case typo
   39: - IIR filter remove legacy a++
   40: 
   41: 
   42: ## [1.6.2] 2025-04-28
   43: ### Fixed
   44: - FFT2R output buffer overrun is fixed
   45: 
   46: ## [1.6.1] 2025-04-17
   47: ### Changed
   48: - The fft4r added function with the same name as for esp32 to be compatible with precompiled libraries
   49: 
   50: ## [1.6.0] 2025-04-16
   51: ### Added
   52: - IIR filter for stereo data processing
   53: - Add DCT-IV and DST-IV 
   54: 
   55: ### Changed
   56: - Improvements for FFT2R and FFT4R for esp32 and esp32s3
   57: - Update 3D graphics applications for M5Stack Core S3 board  
   58: - Bugfix for SNR calculation: free array in case of error 
   59: - Bugfix for determinant calculation in mat.cpp 
   60: - Bugfix esp32s3 sub/mul s8/s16
   61: - Bugfix - definition in fft4_fc32 for esp32p4
   62: - Bugfix for IIR esp32p4
   63: 
   64: ### Removed
   65: 
   66: ## [1.5.2] 2024-08-16
   67: 
   68: ### Changed
   69: - Add esp32p4 chip to chip list into main readme
   70: 
   71: ### Added
   72: - CI test build for Clang
   73: 
   74: ### Removed
   75: 
   76: ## [1.5.1]  2024-08-2
   77: 
   78: ### Added
   79: - Added support for esp32p4 chip
   80: 
   81: ## [1.4.14] 2024-07-31
   82: 
   83: ### Added
   84: - 2D convolution added
   85: 
   86: ## [1.4.13] 2024-05-08
   87: 
   88: ### Added
   89: - ci: add tests for IDF release 5.3
   90: 
   91: ## [1.4.12] 2024-03-21
   92: 
   93: ### Added
   94: - ci: add pre-commit hooks
   95: 
   96: ### Changed
   97: - dock: list of supported targets updated 
   98: 
   99: ## [1.4.11] 2024-02-21
  100: 
  101: ### Added
  102: - Fixed point functions mul/add/sub for esp32 and esp32s3
  103: 
  104: ## [1.4.10] 2023-11-30
  105: 
  106: ### Added
  107: - Demo application for ESP32-S3-BOX-Lite Board
  108: 
  109: ## [1.4.9] 2023-11-09
  110: 
  111: ### Added
  112: - New methods for Mat class to support sub-matrix operations
  113: 
  114: ## [1.4.8] 2023-10-16
  115: 
  116: ### Added
  117: - Audio amplifier application for the esp32-LyraT board
  ... (13 middle lines omitted in --sliced mode) ...
  131: - In dsps_fird_f32() function the coefficients order changed to backward order
  132: 
  133: ## [1.4.5] 2023-07-11
  134: 
  135: ### Added
  136: - Application for Azure IoT board
  137: - Add Esp32-LyraT board application 
  138: 
  139: ## [1.4.4] 2023-07-03
  140: 
  141: ### Changed
  142: - Update documentation build
  143: 
  144: ## [1.4.1] 2023-06-30
  145: 
  146: ### Fixed
  147: - Add Bi-Quad for esp32s3 into common CMakeLists.txt 
  148: 
  149: 
  150: ## [1.4.0] 2023-03-29
  151: 
  152: ### Added
  153: - Complex signal generator dsps_cplx_gen()
  154: - FIR f32 filter optimized for esp32s3
  155: - Memcpy and Memset optimized for esp32s3
  156: 
  157: ### Fixed
  158: - Fix in tests to pass
  159: - Minimum coefficient length for fird_s16
  160: - Include malloc.h into dsps_fft4r_fc32_ansi.c
  161: - Fix for calculation length for dsps_corr_f32_axxx
  162: 
  163: ### Changed
  164: 
  165: ### Removed
  166: 
  167: ## [1.3.0] 2023-03-10
  168: 
  169: ### Added
  170: 
  171: - Fixed point FIR filter with decimation
  172: - Update tag to 1.2.1 for component manager
  173: - Extend dsp_power_of_two() to 32-bit value 
  174: 
  175: ### Fixed
  176: 
  177: - add various links to idf_component.yml, exclude unnecessary files
  178: - cmake: update component CMakeLists.txt file syntax to IDF v4.x+
  179: - docs: move instructions for contributors into CONTRIBUTING.md
  180: - docs: update README.md to use IDF component manager for installation
  181: - drop IDF v4.0 and v4.1 support, add a CI build with IDF release/v5.0
  182: - examples: remove GNU Make instructions from README files
  183: - examples: allow examples to be installed from the component manager
  184: - Fix for fft_cplx2reC_f32 function
  185: - Wno-format-fix related errors
  186: - Wrong path for extra component directory
  187: 
  188: ### Changed
  189: 
  190: ### Removed
  191: 
  192: ## [1.2.0] 2022-09-22
  193: 
```

### `lib/esp-dsp/CONTRIBUTING.md` (3329 bytes, 70 lines)
```markdown
    1: # Contributing
    2: 
    3: Contributions to ESP-DSP project in the form of pull requests, bug reports, and feature requests are welcome!
    4: 
    5: This document covers various topics related to contributions to the ESP-DSP projects. Please read it if you plan to submit a PR!
    6: 
    7: ## CLA
    8: 
    9: We require accepting the contributor's license agreement for all pull requests. When opening a pull request the first time you will be prompted to sign the CLA by the [CLA Assistant](https://cla-assistant.io/) service.
   10: 
   11: ## Large-scale Changes
   12: 
   13: If you'd like to propose a change to the existing APIs or a large-scale refactoring of the implementation, we recommend opening an issue first to discuss this.
   14: 
   15: ## Pre-commit hooks
   16: 
   17: ESP-DSP project uses [pre-commit hooks](https://pre-commit.com/) to perform code formatting and other checks when you run `git commit`.
   18: 
   19: To install pre-commit hooks, run `pip install pre-commit && pre-commit install`. 
   20: 
   21: ## Updating the Benchmarks Table
   22: 
   23: The benchmarks table [esp-dsp-benchmarks.rst](docs/esp-dsp-benchmarks.rst) contains benchmarks for ESP32 and ESP32-S3 CPUs. The benchmarks are collected with compiler optimizations for speed (-Os) and for size (-O2). This table may need to be updated if you have changed the implementations of some of the functions.
   24: 
   25: To build this table:
   26: 
   27: - Build the test application in the `test_app` directory.
   28: - Run "DSP Benchmarks data" test and copy the output into the CSV file [docs/esp_bm_results.csv](docs/esp_bm_results.csv).
   29: - Run the [docs/build_bm_table.py](docs/build_bm_table.py) script to update the benchmarks table [esp-dsp-benchmarks.rst](docs/esp-dsp-benchmarks.rst).
   30: 
   31: If you have added new functions, modify the [benchmarks test](test/test_dsp.c) to call these new functions.
   32: 
   33: ## Supported IDF Versions
   34: 
   35: The component is expected to be usable with multiple supported IDF versions. You can find the list in the [CI workflow file](.gitlab-ci.yml).
   36: 
   37: Note that for compatibility reasons, the component has to support the legacy GNU Make build system which was present up until ESP-IDF v5.0. Remember to add or update `component.mk` and `Makefile` files when adding or changing examples. GNU Make support can be removed from ESP-DSP when IDF v4.4 maintenance period expires.
   38: 
   39: ## Releasing a new version
   40: 
   41: Maintainers should follow the steps below to release a new version of ESP-DSP component. Assuming the new version is `vX.Y.Z`:
   42: 
   43: 1. Ensure you are on the latest `master` branch, then create a new branch:
   44:    ```bash
   45:    git checkout master
   46:    git pull --ff-only origin master
   47:    git checkout -b update_version_vX.Y.Z
   48:    ```
   49: 1. Update the version in [idf_component.yml](idf_component.yml):
   50:    ```yml
   51:    version: "X.Y.Z"
   52:    ```
   53: 1. Commit the changes:
   54:    ```bash
   55:    git add idf_component.yml
   56:    git commit -s -m "version: update to vX.Y.Z"
   57:    ```
   58: 1. Create the new tag:
   59:    ```bash
   60:    git tag -s -a -m "vX.Y.Z" vX.Y.Z
   61:    ```
   62: 1. Push the tag and the branch to the internal repository:
   63:    ```bash
   64:    git push origin update_version_vX.Y.Z
   65:    git push origin vX.Y.Z
   66:    ```
   67: 1. Create the merge request, get it reviewed and merged.
   68: 1. CI will automatically push the tag to Github and will upload the new version to the IDF Component Registry.
   69: 1. Go to https://github.com/espressif/esp-dsp/releases and create a release from the tag vX.Y.Z.
   70: 1. Write the release notes and publish the release.
```

### `lib/esp-dsp/README.md` (5024 bytes, 82 lines)
```markdown
    1: [![Component Registry](https://components.espressif.com/components/espressif/esp-dsp/badge.svg)](https://components.espressif.com/components/espressif/esp-dsp)
    2: 
    3: # Espressif DSP Library
    4: 
    5: ESP-DSP is the official DSP library for all Espressif chips. The library contains optimized functions for [ESP32](https://espressif.com/en/products/hardware/esp32/overview), [ESP32-S3](https://espressif.com/en/products/hardware/esp32s3/overview) and [ESP32P4](https://www.espressif.com/en/products/socs/esp32-p4) chips. 
    6: 
    7: ## Overview
    8: 
    9: ESP-DSP is intended to be used as an [ESP-IDF](https://github.com/espressif/esp-idf) component. For the introduction to ESP-IDF, refer to the [ESP-IDF Programming Guide](https://docs.espressif.com/projects/esp-idf/en/latest/).
   10: 
   11: The ESP-DSP library includes implementations of the following functions:
   12: - Matrix multiplication: [reference](https://docs.espressif.com/projects/esp-dsp/en/latest/esp-dsp-apis.html#matrix-operations-apis)
   13: - Dot product: [reference](https://docs.espressif.com/projects/esp-dsp/en/latest/esp-dsp-apis.html#dot-product), [example](https://github.com/espressif/esp-dsp/tree/master/examples/dotprod)
   14: - FFT: [reference](https://docs.espressif.com/projects/esp-dsp/en/latest/esp-dsp-apis.html#fft), [example](https://github.com/espressif/esp-dsp/tree/master/examples/fft)
   15: - IIR: [reference](https://docs.espressif.com/projects/esp-dsp/en/latest/esp-dsp-apis.html#iir), [example](https://github.com/espressif/esp-dsp/tree/master/examples/iir)
   16: - FIR: [reference](https://docs.espressif.com/projects/esp-dsp/en/latest/esp-dsp-apis.html#fir)
   17: - Vector math operations: [reference](https://docs.espressif.com/projects/esp-dsp/en/latest/esp-dsp-apis.html#math)
   18: - Kalman filter: [reference](https://docs.espressif.com/projects/esp-dsp/en/latest/esp-dsp-apis.html#kalman)
   19: 
   20: Many of the library functions are written in assembly and are optimized for the CPU configuration used in the ESP32. In addition to the optimized implementations, reference implementations written in ANSI C are provided.
   21: 
   22: Function implementations are provided for single precision floating point (32-bit float), and 16-bit signed integers.
   23: 
   24: ## Documentation
   25: 
   26: - [ESP-DSP Overview](https://docs.espressif.com/projects/esp-dsp/en/latest/esp-dsp-library.html)
   27: - [ESP-DSP API Reference](https://docs.espressif.com/projects/esp-dsp/en/latest/esp-dsp-apis.html)
   28: - [ESP-DSP Benchmarks](https://docs.espressif.com/projects/esp-dsp/en/latest/esp-dsp-benchmarks.html)
   29: 
   30: Documentation found in the above links is automatically generated from the contents of this repository. If you find that some information is missing or incomplete, please report an issue.
   31: 
   32: ## Installation and Usage
   33: 
   34: The ESP-DSP library is a component for the [ESP-IDF build system](https://docs.espressif.com/projects/esp-idf/en/latest/api-guides/build-system.html).
   35: 
   36: The recommended way to use the component is to install it from the [IDF Component Registry](https://components.espressif.com/components/espressif/esp-dsp).
   37: 
   38: ### Adding ESP-DSP component to an existing project
   39: 
   40: In the project directory, run:
   41: ```bash
   42: idf.py add-dependency "espressif/esp-dsp"
   43: ```
   44: This will add the esp-dsp component as a dependency to the `main` component of your project. You can also add it by editing the `idf_component.yml` file manually.
   45: 
   46: ### Downloading ESP-DSP examples
   47: 
   48: You can download the example projects from the IDF Component Registry website or use the `idf.py create-project-from-example` command. For example:
   49: 
   50: ```bash
   51: idf.py create-project-from-example "espressif/esp-dsp:basic_math"
   52: ```
   53: 
   54: Please refer to the [IDF Component Registry](https://components.espressif.com/components/espressif/esp-dsp) for the download links and the instructions.
   55: 
   56: You can also use Git to clone this repository and find all the examples in the `examples/` subdirectory. For the list of the examples, please see [README.md](examples/README.md) in the examples directory.
   57: 
   58: ### Building and running ESP-DSP examples
   59: 
   60: Build, flash and monitor as this is usually done for ESP-IDF projects:
   61: 
   62: ```bash
   63: idf.py -p PORT flash monitor
   64: ```
   65: 
   66: where `PORT` is the UART port name of your development board, such as `/dev/ttyUSB0` or `COM1`. 
   67: 
   68: Note that you need to set up ESP-IDF before building the project. Refer to the [ESP-IDF Getting Started Guide](https://docs.espressif.com/projects/esp-idf/en/latest/get-started/index.html) if you don't have the environment set up yet.
   69: 
   70: ## Reporting Issues
   71: 
   72: If you have found an issue in ESP-DSP, or wish to submit an enhancement request, please use the [Issues](https://github.com/espressif/esp-dsp/issues) section on Github.
   73: 
   74: For general questions related to this library, please use the [esp32.com forum](https://esp32.com/).
   75: 
   76: ## Contributing to ESP-DSP
   77: 
   78: Please check [CONTRIBUTING.md](CONTRIBUTING.md) if you'd like to contribute to ESP-DSP.
   79: 
   80: ## Copyrights and License
   81: 
   82: All original source code in this repository is Copyright (C) 2018-2023 Espressif Systems. This source code is licensed under the Apache License 2.0 as described in the file LICENSE.
```

### `lib/esp-dsp/docs/issue_template.md` (3404 bytes, 80 lines)
```markdown
    1: ----------------------------- Delete below -----------------------------
    2: 
    3: If your issue is a general question, starts similar to "How do I..", or is related to 3rd party development kits/libs, please discuss this on our community forum at esp32.com instead.
    4: 
    5: INSTRUCTIONS
    6: ============
    7: 
    8: Before submitting a new issue, please follow the checklist and try to find the answer.
    9: 
   10: - [ ] I have read the documentation [ESP-IDF Programming Guide](https://docs.espressif.com/projects/esp-idf/en/latest/) and the issue is not addressed there.
   11: - [ ] I have updated my IDF branch (master or release) to the latest version and checked that the issue is present there.
   12: - [ ] I have searched the issue tracker for a similar issue and not found a similar issue.
   13: 
   14: If the issue cannot be solved after the steps before, please follow these instructions so we can get the needed information to help you in a quick and effective fashion.
   15: 
   16: 1. Fill in all the fields under **Environment** marked with [ ] by picking the correct option for you in each case and deleting the others.
   17: 2. Describe your problem.
   18: 3. Include [debug logs on the monitor](https://docs.espressif.com/projects/esp-idf/en/latest/get-started/idf-monitor.html#automatically-decoding-addresses) or the [coredump](https://docs.espressif.com/projects/esp-idf/en/latest/api-guides/core_dump.html).
   19: 4. Provide more items under **Other items if possible** can help us better locate your problem.
   20: 5. Use markup (buttons above) and the Preview tab to check what the issue will look like.
   21: 6. Delete these instructions from the above to the below marker lines before submitting this issue.
   22: 
   23: ----------------------------- Delete above -----------------------------
   24: 
   25: ## Environment
   26: 
   27: - Development Kit:      [ESP32-Wrover-Kit|ESP32-DevKitC|ESP32-PICO-Kit|ESP32-LyraT|ESP32-LyraTD-MSC|none]
   28: - Kit version (for WroverKit/PicoKit/DevKitC): [v1|v2|v3|v4]
   29: - Module or chip used:  [ESP32-WROOM-32|ESP32-WROOM-32D|ESP32-WROOM-32U|ESP32-WROVER|ESP32-WROVER-I|ESP32-WROVER-B|ESP32-WROVER-IB|ESP32-SOLO-1|ESP32-PICO-D4|ESP32]
   30: - IDF version (run ``git describe --tags`` to find it): 
   31:     // v3.2-dev-1148-g96cd3b75c
   32: - Build System:         [Make|CMake]
   33: - Compiler version (run ``xtensa-esp32-elf-gcc --version`` to find it):
   34:     // 1.22.0-80-g6c4433a
   35: - Operating System:     [Windows|Linux|macOS]
   36: - Power Supply:         [USB|external 5V|external 3.3V|Battery]
   37: 
   38: ## Problem Description
   39: 
   40: //Detailed problem description goes here.
   41: 
   42: ### Expected Behavior
   43: 
   44: ### Actual Behavior
   45: 
   46: ### Steps to repropduce
   47: 
   48: 1. step1
   49: 2. ...
   50: 
   51: // It helps if you attach a picture of your setup/wiring here.
   52: 
   53: 
   54: ### Code to reproduce this issue
   55: 
   56: ```cpp
   57: // the code should be wrapped in the ```cpp tag so that it will be displayed better.
   58: #include "esp_log.h"
   59: 
   60: void app_main()
   61: {
   62:     
   63: }
   64: 
   65: ```
   66: // If your code is longer than 30 lines, [GIST](https://gist.github.com) is preferred.
   67: 
   68: ## Debug Logs
   69: 
   70: ```
   71: Debug log goes here, should contain the backtrace, as well as the reset source if it is a crash.
   72: Please copy the plain text here for us to search the error log. Or attach the complete logs but leave the main part here if the log is *too* long.
   73: ```
   74: 
   75: ## Other items if possible
   76: 
   77: - [ ] sdkconfig file (attach the sdkconfig file from your project folder)
   78: - [ ] elf file in the ``build`` folder (**note this may contain all the code details and symbols of your project.**)
   79: - [ ] coredump (This provides stacks of tasks.) 
   80: 
```

### `lib/esp-dsp/modules/common/include/dsp_common.h` (2321 bytes, 90 lines)
```cpp
    1: // Copyright 2018-2022 Espressif Systems (Shanghai) PTE LTD
    2: //
    3: // Licensed under the Apache License, Version 2.0 (the "License");
    4: // you may not use this file except in compliance with the License.
    5: // You may obtain a copy of the License at
    6: //
    7: //     http://www.apache.org/licenses/LICENSE-2.0
    8: //
    9: // Unless required by applicable law or agreed to in writing, software
   10: // distributed under the License is distributed on an "AS IS" BASIS,
   11: // WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
   12: // See the License for the specific language governing permissions and
   13: // limitations under the License.
   14: 
   15: #ifndef _dsp_common_H_
   16: #define _dsp_common_H_
   17: #include <stdint.h>
   18: #include <stdbool.h>
   19: #include "dsp_err.h"
   20: #include "esp_idf_version.h"
   21: 
   22: #if defined(__XTENSA__) || defined(__riscv)
   23: #if ESP_IDF_VERSION >= ESP_IDF_VERSION_VAL(4, 4, 0)
   24: #include "esp_cpu.h"
   25: #else
   26: #include "soc/cpu.h"
   27: #endif
   28: #endif
   29: 
   30: #ifdef __cplusplus
   31: extern "C"
   32: {
   33: #endif
   34: 
   35: /**
   36:  * @brief      check power of two
   37:  * The function check if the argument is power of 2.
   38:  * The implementation use ANSI C and could be compiled and run on any platform
   39:  *
   40:  * @return
   41:  *      - true if x is power of two
   42:  *      - false if no
   43:  */
   44: bool dsp_is_power_of_two(int x);
   45: 
   46: 
   47: /**
   48:  * @brief      Power of two
   49:  * The function return power of 2 for values 2^N.
   50:  * The implementation use ANSI C and could be compiled and run on any platform
   51:  *
   52:  * @return
   53:  *      - power of two
   54:  */
   55: int dsp_power_of_two(int x);
   56: 
   57: 
   58: /**
   59:  * @brief   Logginng for esp32s3 TIE core
   60:  * Registers covered q0 to q7, ACCX and SAR_BYTE
   61:  *
   62:  * @param n_regs: number of registers to be logged at once
   63:  * @param ...: register codes 0, 1, 2, 3, 4, 5, 6, 7, 'a', 's'
   64:  *
   65:  * @return ESP_OK
   66:  *
   67:  */
   68: esp_err_t tie_log(int n_regs, ...);
   69: 
   70: #ifdef __cplusplus
   71: }
   72: #endif
   73: 
   74: // esp_cpu_get_ccount function is implemented in IDF 4.1 and later
   75: #if defined(__XTENSA__) || defined(__riscv)
   76: #if ESP_IDF_VERSION >= ESP_IDF_VERSION_VAL(5, 0, 0)
   77: #define dsp_get_cpu_cycle_count  esp_cpu_get_cycle_count
   78: #else
   79: #if ESP_IDF_VERSION >= ESP_IDF_VERSION_VAL(4, 1, 0)
   80: #define dsp_get_cpu_cycle_count  esp_cpu_get_ccount
   81: #else
   82: #define dsp_get_cpu_cycle_count  xthal_get_ccount
   83: #endif
   84: #endif // ESP_IDF_VERSION
   85: #else
   86: // Linux Target
   87: #include <x86intrin.h>
   88: #define dsp_get_cpu_cycle_count  __rdtsc
   89: #endif
   90: #endif // _dsp_common_H_
```

### `lib/esp-dsp/modules/common/include/dsp_err.h` (752 bytes, 23 lines)
```cpp
    1: // Copyright 2018-2019 Espressif Systems (Shanghai) PTE LTD
    2: //
    3: // Licensed under the Apache License, Version 2.0 (the "License");
    4: // you may not use this file except in compliance with the License.
    5: // You may obtain a copy of the License at
    6: //
    7: //     http://www.apache.org/licenses/LICENSE-2.0
    8: //
    9: // Unless required by applicable law or agreed to in writing, software
   10: // distributed under the License is distributed on an "AS IS" BASIS,
   11: // WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
   12: // See the License for the specific language governing permissions and
   13: // limitations under the License.
   14: 
   15: 
   16: #ifndef _DSP_ERR_H_
   17: #define _DSP_ERR_H_
   18: 
   19: #include "stdint.h"
   20: #include "esp_err.h"
   21: #include "dsp_err_codes.h"
   22: 
   23: #endif // _DSP_ERR_H_
```

### `lib/esp-dsp/modules/common/include/dsp_err_codes.h` (1228 bytes, 28 lines)
```cpp
    1: // Copyright 2018-2022 Espressif Systems (Shanghai) PTE LTD
    2: //
    3: // Licensed under the Apache License, Version 2.0 (the "License");
    4: // you may not use this file except in compliance with the License.
    5: // You may obtain a copy of the License at
    6: //
    7: //     http://www.apache.org/licenses/LICENSE-2.0
    8: //
    9: // Unless required by applicable law or agreed to in writing, software
   10: // distributed under the License is distributed on an "AS IS" BASIS,
   11: // WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
   12: // See the License for the specific language governing permissions and
   13: // limitations under the License.
   14: 
   15: #ifndef _dsp_error_codes_H_
   16: #define _dsp_error_codes_H_
   17: 
   18: #define DSP_OK                          0 // For internal use only. Please use ESP_OK instead
   19: #define ESP_ERR_DSP_BASE                0x70000
   20: #define ESP_ERR_DSP_INVALID_LENGTH      (ESP_ERR_DSP_BASE + 1)
   21: #define ESP_ERR_DSP_INVALID_PARAM       (ESP_ERR_DSP_BASE + 2)
   22: #define ESP_ERR_DSP_PARAM_OUTOFRANGE    (ESP_ERR_DSP_BASE + 3)
   23: #define ESP_ERR_DSP_UNINITIALIZED       (ESP_ERR_DSP_BASE + 4)
   24: #define ESP_ERR_DSP_REINITIALIZED       (ESP_ERR_DSP_BASE + 5)
   25: #define ESP_ERR_DSP_ARRAY_NOT_ALIGNED   (ESP_ERR_DSP_BASE + 6)
   26: 
   27: 
   28: #endif // _dsp_error_codes_H_
```

### `lib/esp-dsp/modules/common/include/dsp_platform.h` (1002 bytes, 33 lines)
```cpp
    1: // Copyright 2018-2019 Espressif Systems (Shanghai) PTE LTD
    2: //
    3: // Licensed under the Apache License, Version 2.0 (the "License");
    4: // you may not use this file except in compliance with the License.
    5: // You may obtain a copy of the License at
    6: //
    7: //     http://www.apache.org/licenses/LICENSE-2.0
    8: //
    9: // Unless required by applicable law or agreed to in writing, software
   10: // distributed under the License is distributed on an "AS IS" BASIS,
   11: // WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
   12: // See the License for the specific language governing permissions and
   13: // limitations under the License.
   14: 
   15: 
   16: #ifndef dsp_platform_h_
   17: #define dsp_platform_h_
   18: #include "esp_idf_version.h"
   19: 
   20: #if defined(__XTENSA__) || defined(__riscv)
   21: #if ESP_IDF_VERSION >= ESP_IDF_VERSION_VAL(4, 4, 0)
   22: #include "esp_cpu.h"
   23: #else
   24: #include "soc/cpu.h"
   25: #endif
   26: #endif
   27: 
   28: #include "freertos/FreeRTOS.h"
   29: #include "freertos/portable.h"
   30: #include "freertos/task.h"
   31: #include "freertos/semphr.h"
   32: 
   33: #endif // dsp_platform_h_
```

### `lib/esp-dsp/modules/common/include/dsp_tests.h` (1410 bytes, 38 lines)
```cpp
    1: // Copyright 2018-2019 Espressif Systems (Shanghai) PTE LTD
    2: //
    3: // Licensed under the Apache License, Version 2.0 (the "License");
    4: // you may not use this file except in compliance with the License.
    5: // You may obtain a copy of the License at
    6: //
    7: //     http://www.apache.org/licenses/LICENSE-2.0
    8: //
    9: // Unless required by applicable law or agreed to in writing, software
   10: // distributed under the License is distributed on an "AS IS" BASIS,
   11: // WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
   12: // See the License for the specific language governing permissions and
   13: // limitations under the License.
   14: 
   15: #ifndef _DSP_TESTS_H_
   16: #define _DSP_TESTS_H_
   17: 
   18: #include <stdlib.h>
   19: #include "esp_idf_version.h"
   20: #include "esp_dsp.h"
   21: 
   22: #define TEST_ASSERT_EXEC_IN_RANGE(min_exec, max_exec, actual) \
   23:     if (actual >= max_exec) { \
   24:         ESP_LOGE("", "Time error. Expected max: %i, reached: %i", (int)max_exec, (int)actual);\
   25:         TEST_ASSERT_MESSAGE (false, "Exec time takes more than expected! ");\
   26:     }\
   27:     if (actual < min_exec) {\
   28:         ESP_LOGE("", "Time error. Expected min: %i, reached: %i", (int)min_exec, (int)actual);\
   29:         TEST_ASSERT_MESSAGE (false, "Exec time takes less then expected!");\
   30:     }
   31: 
   32: 
   33: // memalign function is implemented in IDF 4.3 and later
   34: #if ESP_IDF_VERSION <= ESP_IDF_VERSION_VAL(4, 3, 0)
   35: #define memalign(align_, size_) malloc(size_)
   36: #endif
   37: 
   38: #endif // _DSP_TESTS_H_
```

### `lib/esp-dsp/modules/common/include/dsp_types.h` (938 bytes, 36 lines)
```cpp
    1: #ifndef _dsp_types_H_
    2: #define _dsp_types_H_
    3: #include <stdint.h>
    4: #include <stdbool.h>
    5: #include <inttypes.h>
    6: 
    7: // union to simplify access to the 16 bit data
    8: typedef union sc16_u {
    9:     struct {
   10:         int16_t re;
   11:         int16_t im;
   12:     };
   13:     uint32_t data;
   14: } sc16_t;
   15: 
   16: typedef union fc32_u {
   17:     struct {
   18:         float re;
   19:         float im;
   20:     };
   21:     uint64_t data;
   22: } fc32_t;
   23: 
   24: typedef struct image2d_s {
   25:     void *data; // could be int8_t, unt8_t, int16_t, unt16_t, float
   26:     int step_x; // step of elements by X
   27:     int step_y; // step of elements by Y, usually is 1
   28:     int stride_x; // stride width: size of the elements in X axis * by step_x + padding
   29:     int stride_y; // stride height: size of the elements in Y axis * by step_y + padding
   30:     // Point[x,y] = data[width*y*step_y + x*step_x];
   31:     // Full data size = width*height
   32:     int size_x;  // image width
   33:     int size_y;  // image height
   34: } image2d_t;
   35: 
   36: #endif // _dsp_types_H_
```

### `lib/esp-dsp/modules/common/include/esp_dsp.h` (1471 bytes, 66 lines)
```cpp
    1: // Copyright 2018-2023 Espressif Systems (Shanghai) PTE LTD
    2: //
    3: // Licensed under the Apache License, Version 2.0 (the "License");
    4: // you may not use this file except in compliance with the License.
    5: // You may obtain a copy of the License at
    6: //
    7: //     http://www.apache.org/licenses/LICENSE-2.0
    8: //
    9: // Unless required by applicable law or agreed to in writing, software
   10: // distributed under the License is distributed on an "AS IS" BASIS,
   11: // WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
   12: // See the License for the specific language governing permissions and
   13: // limitations under the License.
   14: 
   15: #ifndef _esp_dsp_H_
   16: #define _esp_dsp_H_
   17: 
   18: #ifdef __cplusplus
   19: extern "C"
   20: {
   21: #endif
   22: 
   23: // Common includes
   24: #include "dsp_common.h"
   25: #include "dsp_types.h"
   26: 
   27: // Signal processing
   28: #include "dsps_dotprod.h"
   29: #include "dsps_math.h"
   30: #include "dsps_fir.h"
   31: #include "dsps_resampler.h"
   32: #include "dsps_biquad.h"
   33: #include "dsps_biquad_gen.h"
   34: #include "dsps_wind.h"
   35: #include "dsps_conv.h"
   36: #include "dsps_corr.h"
   37: 
   38: #include "dsps_d_gen.h"
   39: #include "dsps_h_gen.h"
   40: #include "dsps_tone_gen.h"
   41: #include "dsps_snr.h"
   42: #include "dsps_sfdr.h"
   43: 
   44: #include "dsps_fft2r.h"
   45: #include "dsps_fft4r.h"
   46: #include "dsps_dct.h"
   47: 
   48: // Matrix operations
   49: #include "dspm_matrix.h"
   50: 
   51: // Support functions
   52: #include "dsps_view.h"
   53: 
   54: // Image processing functions:
   55: #include "dspi_dotprod.h"
   56: #include "dspi_conv.h"
   57: 
   58: #ifdef __cplusplus
   59: }
   60: #endif
   61: 
   62: #ifdef __cplusplus
   63: #include "mat.h"
   64: #endif
   65: 
   66: #endif // _esp_dsp_H_
```

### `lib/esp-dsp/modules/common/include_sim/esp_attr.h` (756 bytes, 21 lines)
```cpp
    1: // Copyright 2018-2020 spressif Systems (Shanghai) PTE LTD
    2: //
    3: // Licensed under the Apache License, Version 2.0 (the "License");
    4: // you may not use this file except in compliance with the License.
    5: // You may obtain a copy of the License at
    6: //
    7: //     http://www.apache.org/licenses/LICENSE-2.0
    8: //
    9: // Unless required by applicable law or agreed to in writing, software
   10: // distributed under the License is distributed on an "AS IS" BASIS,
   11: // WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
   12: // See the License for the specific language governing permissions and
   13: // limitations under the License.
   14: 
   15: // This file include definitions that are emulate esp-idf error codes
   16: 
   17: #ifndef _esp_attr_h_
   18: #define _esp_attr_h_
   19: 
   20: 
   21: #endif // _esp_attr_h_
```

### `lib/esp-dsp/modules/common/include_sim/esp_err.h` (879 bytes, 29 lines)
```cpp
    1: // Copyright 2018-2020 spressif Systems (Shanghai) PTE LTD
    2: //
    3: // Licensed under the Apache License, Version 2.0 (the "License");
    4: // you may not use this file except in compliance with the License.
    5: // You may obtain a copy of the License at
    6: //
    7: //     http://www.apache.org/licenses/LICENSE-2.0
    8: //
    9: // Unless required by applicable law or agreed to in writing, software
   10: // distributed under the License is distributed on an "AS IS" BASIS,
   11: // WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
   12: // See the License for the specific language governing permissions and
   13: // limitations under the License.
   14: 
   15: // This file include definitions that are emulate esp-idf error codes
   16: 
   17: #ifndef _esp_err_h_
   18: #define _esp_err_h_
   19: 
   20: #include <stdlib.h>
   21: typedef int esp_err_t;
   22: 
   23: #define ESP_OK 0
   24: 
   25: #ifndef M_PI
   26: #define M_PI 3.14159265358979323846
   27: #endif // M_PI
   28: 
   29: #endif // _esp_err_h_
```

