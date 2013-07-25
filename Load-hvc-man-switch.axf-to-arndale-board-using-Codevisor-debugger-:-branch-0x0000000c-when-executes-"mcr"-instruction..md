When executes "mcr" instruction line 90, pc branchs 0x0000000c. 

![branch 0x0000000c](https://photos-4.dropbox.com/t/0/AAAGmN18RKDHvdr-SFunW_tR_upsvBW4caauXhBhZdwRBA/12/93384815/png/32x32/3/_/1/2/2013-07-25%2014%3B33%3B23.PNG/ez_rAYQNdxdRgRyL4vjMXzkLVB6BX0RWMGLLZN2_z1c?size=1024x768)

hvc_man_switch.axf from "Merge branch 'arndale'..." git log.

I follows below steps. 

1. Stop auto boot.
==================
![boot](https://photos-3.dropbox.com/t/0/AAB1bE9p03OzekSUAl6x8euLo1DbBiM3GGN_exfnC1TN-w/12/93384815/png/32x32/3/_/1/2/2013-07-25%2014%3B28%3B23.PNG/-WPr0v_spaw45dKirRjCzUQJHqjcoO91KTNNpehX9kc?size=1024x768)

2. Set interface-SYSTEM 
==================
![interface option](https://photos-5.dropbox.com/t/0/AABIAXuNnyxe-ULQWJ99t8jsFsygcaOPD841mpoC6mdVUw/12/93384815/png/32x32/3/_/1/2/2013-07-25%2014%3B29%3B13.PNG/LXsCbucyJ_333lnhqB6UzjDx2epocHjQS54uGy9Zk2k?size=1024x768)

3. Test JTAG Scan
==================
![scan test](https://photos-1.dropbox.com/t/0/AADRx0pqYzFVjcBNI-_BBBzEDUfaiBBGzEdddTXZwhEBkw/12/93384815/png/32x32/3/_/1/2/2013-07-25%2014%3B29%3B32.PNG/m4I8pG__N45YKVzdwcJi19bONrqZE5-ZSDgx4bM9uCg?size=1024x768)

4. Set Vector Catch Option 
==================
![Vector caatch](https://photos-5.dropbox.com/t/0/AAAU3vXgA3YPk28L0VOGRD6tGZytiE82Yd-yOVS9ZYjkVA/12/93384815/png/32x32/3/_/1/2/2013-07-25%2014%3B33%3B43.PNG/q5AbG0YLR2nrGtyCRFqka8nNFJ24s_JNxVSxE5nYL9o?size=1024x768)

5. Load a symbol image
==================
![Load symbol image](https://photos-1.dropbox.com/t/0/AABi2u7lmSue3jLzuVcKiUv4V6EzjI8EFiEgjKbpOeepjw/12/93384815/png/32x32/3/_/1/2/2013-07-25%2014%3B30%3B54.PNG/-58q2sczKXL3tLB2XHpzZjv6GTaMajQoZGN6N1r2sPw?size=1024x768)

6. Click F4, to show next statement
==================
![f4 for view code](https://photos-4.dropbox.com/t/0/AABshb1Jo2TuqjGkq0bsLk_RZgHRmd8k_xLrmxh-QLztHQ/12/93384815/png/32x32/3/_/1/2/2013-07-25%2014%3B31%3B34.PNG/yj0uAUhrKDv1QzDe3YCtV5up8NRra1Wyr9-eo5bUIcs?size=1024x768)

7. View Debug List View.
==================
![Debug List View](https://photos-6.dropbox.com/t/0/AACvlc-q-H_Y2hjtX0k8GlY3Aq4B-5txPOzYAOHTfh0m4A/12/93384815/png/32x32/3/_/1/2/2013-07-25%2014%3B32%3B00.PNG/XfUJf5GN77ch3MCtn8lDm6D5Yzaf607y1D34fP-Kick?size=1024x768)

8. Test Next instruction.
==================
![test next instruction](https://photos-5.dropbox.com/t/0/AACn220l3KyTsWaLf1gnpwcN01U7YiO-4FwUVYp-m1L7Og/12/93384815/png/32x32/3/_/1/2/2013-07-25%2014%3B32%3B37.PNG/LTVxnhkQjEwjAFXUHLLKcX2CjaXOBat4KcTlU5mqpHA?size=1024x768)

9. When executes "mcr" instruction line 90, pc branchs 0x0000000c. 
==================
![branch 0x0000000c](https://photos-4.dropbox.com/t/0/AAAGmN18RKDHvdr-SFunW_tR_upsvBW4caauXhBhZdwRBA/12/93384815/png/32x32/3/_/1/2/2013-07-25%2014%3B33%3B23.PNG/ez_rAYQNdxdRgRyL4vjMXzkLVB6BX0RWMGLLZN2_z1c?size=1024x768)

10. My CVD version
==================
![version](https://photos-2.dropbox.com/t/0/AAC-qL41NCMU8uJHOrNnyQ6Y389SX4oDDoxVM7bQ65PSSA/12/93384815/png/32x32/3/_/1/2/2013-07-25%2015%3B05%3B24.PNG/5milTkw-4oOzXo3ki1btMqyiyzGtJNthPEjBr1_6D-g?size=1024x768)