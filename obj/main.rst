                              1 ;--------------------------------------------------------
                              2 ; File Created by SDCC : free open source ANSI-C Compiler
                              3 ; Version 3.6.8 #9946 (Linux)
                              4 ;--------------------------------------------------------
                              5 	.module main
                              6 	.optsdcc -mz80
                              7 	
                              8 ;--------------------------------------------------------
                              9 ; Public variables in this module
                             10 ;--------------------------------------------------------
                             11 	.globl _main
                             12 	.globl _t_stop
                             13 	.globl _t_start
                             14 	.globl _r_stop
                             15 	.globl _r_start
                             16 	.globl _i_stop
                             17 	.globl _i_start
                             18 	.globl _h_stop
                             19 	.globl _h_start
                             20 	.globl _g_stop
                             21 	.globl _g_start
                             22 	.globl _g_setup
                             23 	.globl _v_init
                             24 	.globl _InitSound
                             25 ;--------------------------------------------------------
                             26 ; special function registers
                             27 ;--------------------------------------------------------
                             28 ;--------------------------------------------------------
                             29 ; ram data
                             30 ;--------------------------------------------------------
                             31 	.area _DATA
                             32 ;--------------------------------------------------------
                             33 ; ram data
                             34 ;--------------------------------------------------------
                             35 	.area _INITIALIZED
                             36 ;--------------------------------------------------------
                             37 ; absolute external ram data
                             38 ;--------------------------------------------------------
                             39 	.area _DABS (ABS)
                             40 ;--------------------------------------------------------
                             41 ; global & static initialisations
                             42 ;--------------------------------------------------------
                             43 	.area _HOME
                             44 	.area _GSINIT
                             45 	.area _GSFINAL
                             46 	.area _GSINIT
                             47 ;--------------------------------------------------------
                             48 ; Home
                             49 ;--------------------------------------------------------
                             50 	.area _HOME
                             51 	.area _HOME
                             52 ;--------------------------------------------------------
                             53 ; code
                             54 ;--------------------------------------------------------
                             55 	.area _CODE
                             56 ;src/main.c:22: void main(void) {
                             57 ;	---------------------------------
                             58 ; Function main
                             59 ; ---------------------------------
   217F                      60 _main::
   217F 3B            [ 6]   61 	dec	sp
                             62 ;src/main.c:24: bool quit = false;
   2180 FD 21 00 00   [14]   63 	ld	iy, #0
   2184 FD 39         [15]   64 	add	iy, sp
   2186 FD 36 00 00   [19]   65 	ld	0 (iy), #0x00
                             66 ;src/main.c:28: g_setup();
   218A CD 1A 02      [17]   67 	call	_g_setup
                             68 ;src/main.c:31: v_init();
   218D CD 32 32      [17]   69 	call	_v_init
                             70 ;src/main.c:34: InitSound();
   2190 CD BD 68      [17]   71 	call	_InitSound
                             72 ;src/main.c:40: key = t_start(false);
   2193 AF            [ 4]   73 	xor	a, a
   2194 F5            [11]   74 	push	af
   2195 33            [ 6]   75 	inc	sp
   2196 CD F9 25      [17]   76 	call	_t_start
   2199 33            [ 6]   77 	inc	sp
                             78 ;src/main.c:43: while (!quit) {
   219A                      79 00112$:
   219A FD 21 00 00   [14]   80 	ld	iy, #0
   219E FD 39         [15]   81 	add	iy, sp
   21A0 FD CB 00 46   [20]   82 	bit	0, 0 (iy)
   21A4 C2 27 22      [10]   83 	jp	NZ, 00114$
                             84 ;src/main.c:44: quit = key == Key_0;
   21A7 7D            [ 4]   85 	ld	a, l
   21A8 D6 04         [ 7]   86 	sub	a, #0x04
   21AA 20 08         [12]   87 	jr	NZ,00147$
   21AC 7C            [ 4]   88 	ld	a, h
   21AD 3D            [ 4]   89 	dec	a
   21AE 20 04         [12]   90 	jr	NZ,00147$
   21B0 3E 01         [ 7]   91 	ld	a,#0x01
   21B2 18 01         [12]   92 	jr	00148$
   21B4                      93 00147$:
   21B4 AF            [ 4]   94 	xor	a,a
   21B5                      95 00148$:
   21B5 33            [ 6]   96 	inc	sp
   21B6 F5            [11]   97 	push	af
   21B7 33            [ 6]   98 	inc	sp
                             99 ;src/main.c:46: if (key == Key_1) {
   21B8 7D            [ 4]  100 	ld	a, l
   21B9 D6 08         [ 7]  101 	sub	a, #0x08
   21BB 20 16         [12]  102 	jr	NZ,00110$
   21BD 7C            [ 4]  103 	ld	a, h
   21BE 3D            [ 4]  104 	dec	a
   21BF 20 12         [12]  105 	jr	NZ,00110$
                            106 ;src/main.c:49: t_stop();
   21C1 CD E2 26      [17]  107 	call	_t_stop
                            108 ;src/main.c:50: r_start();
   21C4 CD 34 22      [17]  109 	call	_r_start
                            110 ;src/main.c:51: r_stop();
   21C7 CD AA 23      [17]  111 	call	_r_stop
                            112 ;src/main.c:54: key = t_start(false);
   21CA AF            [ 4]  113 	xor	a, a
   21CB F5            [11]  114 	push	af
   21CC 33            [ 6]  115 	inc	sp
   21CD CD F9 25      [17]  116 	call	_t_start
   21D0 33            [ 6]  117 	inc	sp
   21D1 18 C7         [12]  118 	jr	00112$
   21D3                     119 00110$:
                            120 ;src/main.c:55: } else if (key == Key_3) {
   21D3 7D            [ 4]  121 	ld	a, l
   21D4 D6 07         [ 7]  122 	sub	a, #0x07
   21D6 20 17         [12]  123 	jr	NZ,00107$
   21D8 7C            [ 4]  124 	ld	a, h
   21D9 D6 02         [ 7]  125 	sub	a, #0x02
   21DB 20 12         [12]  126 	jr	NZ,00107$
                            127 ;src/main.c:58: t_stop();
   21DD CD E2 26      [17]  128 	call	_t_stop
                            129 ;src/main.c:59: h_start();
   21E0 CD 77 1C      [17]  130 	call	_h_start
                            131 ;src/main.c:60: h_stop();
   21E3 CD 9B 1E      [17]  132 	call	_h_stop
                            133 ;src/main.c:63: key = t_start(false);
   21E6 AF            [ 4]  134 	xor	a, a
   21E7 F5            [11]  135 	push	af
   21E8 33            [ 6]  136 	inc	sp
   21E9 CD F9 25      [17]  137 	call	_t_start
   21EC 33            [ 6]  138 	inc	sp
   21ED 18 AB         [12]  139 	jr	00112$
   21EF                     140 00107$:
                            141 ;src/main.c:64: } else if (key == Key_4) {
   21EF 7D            [ 4]  142 	ld	a, l
   21F0 D6 07         [ 7]  143 	sub	a, #0x07
   21F2 20 16         [12]  144 	jr	NZ,00104$
   21F4 7C            [ 4]  145 	ld	a, h
   21F5 3D            [ 4]  146 	dec	a
   21F6 20 12         [12]  147 	jr	NZ,00104$
                            148 ;src/main.c:67: t_stop();
   21F8 CD E2 26      [17]  149 	call	_t_stop
                            150 ;src/main.c:68: i_start();
   21FB CD C7 20      [17]  151 	call	_i_start
                            152 ;src/main.c:69: i_stop();
   21FE CD 08 21      [17]  153 	call	_i_stop
                            154 ;src/main.c:72: key = t_start(false);
   2201 AF            [ 4]  155 	xor	a, a
   2202 F5            [11]  156 	push	af
   2203 33            [ 6]  157 	inc	sp
   2204 CD F9 25      [17]  158 	call	_t_start
   2207 33            [ 6]  159 	inc	sp
   2208 18 90         [12]  160 	jr	00112$
   220A                     161 00104$:
                            162 ;src/main.c:73: } else if (key == Key_9) {
   220A 7D            [ 4]  163 	ld	a, l
   220B D6 04         [ 7]  164 	sub	a, #0x04
   220D 20 8B         [12]  165 	jr	NZ,00112$
   220F 7C            [ 4]  166 	ld	a, h
   2210 D6 02         [ 7]  167 	sub	a, #0x02
   2212 20 86         [12]  168 	jr	NZ,00112$
                            169 ;src/main.c:76: t_stop();
   2214 CD E2 26      [17]  170 	call	_t_stop
                            171 ;src/main.c:77: g_start();
   2217 CD 4D 03      [17]  172 	call	_g_start
                            173 ;src/main.c:78: g_stop();
   221A CD 54 04      [17]  174 	call	_g_stop
                            175 ;src/main.c:81: key = t_start(false);
   221D AF            [ 4]  176 	xor	a, a
   221E F5            [11]  177 	push	af
   221F 33            [ 6]  178 	inc	sp
   2220 CD F9 25      [17]  179 	call	_t_start
   2223 33            [ 6]  180 	inc	sp
   2224 C3 9A 21      [10]  181 	jp	00112$
   2227                     182 00114$:
                            183 ;src/main.c:86: if (quit)
   2227 21 00 00      [10]  184 	ld	hl, #0+0
   222A 39            [11]  185 	add	hl, sp
   222B CB 46         [12]  186 	bit	0, (hl)
   222D 28 03         [12]  187 	jr	Z,00117$
                            188 ;src/main.c:87: t_stop();
   222F CD E2 26      [17]  189 	call	_t_stop
   2232                     190 00117$:
   2232 33            [ 6]  191 	inc	sp
   2233 C9            [10]  192 	ret
                            193 	.area _CODE
                            194 	.area _INITIALIZER
                            195 	.area _CABS (ABS)
