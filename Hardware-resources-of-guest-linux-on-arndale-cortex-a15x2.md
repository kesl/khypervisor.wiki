_Initial Draft Oct. 10th 2013_

# Hardware Resources


<pre>
S5P_PA_CHIPID 0x10000000 SZ_4K,
S5P_PA_SYSCON 0x10050000 SZ_64K,
S5P_PA_TIMER 0x12DD0000 SZ_16K
S3C_PA_WDT 0x101D0000 SZ_4K
S5P_PA_SROMC 0x12250000 SZ_4K
S5P_PA_HSPHY 0x12130000  SZ_4K
EXYNOS5_PA_SYSTIMER 0x101C0000 SZ_4K
EXYNOS5_PA_SYSRAM 0x02020000 SZ_4K
EXYNOS5_PA_CMU 0x10010000 144 * SZ_1K
EXYNOS5_PA_PMU 0x10040000 SZ_64K
EXYNOS5_PA_COMBINER 0x10440000 SZ_4K
S3C_PA_UART 0x12C00000 SZ_512K
EXYNOS5_PA_SYSRAM_NS 0x0204F000 SZ_4K
</pre>

### $ cat /proc/iomem
<pre>
11c10000-11c11000 : s3c-pl330.0
121a0000-121a1000 : s3c-pl330.1
121b0000-121b1000 : s3c-pl330.2
12c00000-12c000ff : s5pv210-uart.0
  12c00000-12c000ff : s5pv210-uart
12c10000-12c100ff : s5pv210-uart.1
  12c10000-12c100ff : s5pv210-uart
12c20000-12c200ff : s5pv210-uart.2
  12c20000-12c200ff : s5pv210-uart
12c30000-12c300ff : s5pv210-uart.3
  12c30000-12c300ff : s5pv210-uart
40000000-bfefffff : System RAM
  40205000-404bcfff : Kernel text
  404be000-40543b07 : Kernel data

</pre>

### $ cat /proc/interrupts
<pre>
# cat /proc/interrupts
           CPU0       
 24:         28  s3c-uart  s5pv210-uart
 25:          1  s3c-uart
 26:         94  s3c-uart  s5pv210-uart
379:         97  COMBINER  mct_comp_irq
Err:          0

</pre>
