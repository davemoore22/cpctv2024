                              1 ;--------------------------------------------------------
                              2 ; File Created by SDCC : free open source ANSI-C Compiler
                              3 ; Version 3.6.8 #9946 (Linux)
                              4 ;--------------------------------------------------------
                              5 	.module victory
                              6 	.optsdcc -mz80
                              7 	
                              8 ;--------------------------------------------------------
                              9 ; Public variables in this module
                             10 ;--------------------------------------------------------
                             11 	.globl _v_print
                             12 	.globl _v_wipe_scr
                             13 	.globl _v_clr_scr
                             14 	.globl _v_reset_pal_v
                             15 	.globl _v_reset_pal
                             16 	.globl _v_blk_scr
                             17 	.globl _StopMusic
                             18 	.globl _cpct_zx7b_decrunch_s
                             19 	.globl _cpct_isAnyKeyPressed
                             20 	.globl _cpct_isKeyPressed
                             21 	.globl _cpct_scanKeyboard
                             22 	.globl _c_scr_start
                             23 	.globl _c_can_continue
                             24 	.globl _c_scr_stop
                             25 ;--------------------------------------------------------
                             26 ; special function registers
                             27 ;--------------------------------------------------------
                             28 ;--------------------------------------------------------
                             29 ; ram data
                             30 ;--------------------------------------------------------
                             31 	.area _DATA
   A083                      32 _music:
   A083                      33 	.ds 1
                             34 ;--------------------------------------------------------
                             35 ; ram data
                             36 ;--------------------------------------------------------
                             37 	.area _INITIALIZED
                             38 ;--------------------------------------------------------
                             39 ; absolute external ram data
                             40 ;--------------------------------------------------------
                             41 	.area _DABS (ABS)
                             42 ;--------------------------------------------------------
                             43 ; global & static initialisations
                             44 ;--------------------------------------------------------
                             45 	.area _HOME
                             46 	.area _GSINIT
                             47 	.area _GSFINAL
                             48 	.area _GSINIT
                             49 ;--------------------------------------------------------
                             50 ; Home
                             51 ;--------------------------------------------------------
                             52 	.area _HOME
                             53 	.area _HOME
                             54 ;--------------------------------------------------------
                             55 ; code
                             56 ;--------------------------------------------------------
                             57 	.area _CODE
                             58 ;src/victory.c:29: void c_scr_start(void) {
                             59 ;	---------------------------------
                             60 ; Function c_scr_start
                             61 ; ---------------------------------
   2883                      62 _c_scr_start::
   2883 DD E5         [15]   63 	push	ix
   2885 DD 21 00 00   [14]   64 	ld	ix,#0
   2889 DD 39         [15]   65 	add	ix,sp
   288B F5            [11]   66 	push	af
   288C 3B            [ 6]   67 	dec	sp
                             68 ;src/victory.c:31: bool kp = false;
   288D 0E 00         [ 7]   69 	ld	c, #0x00
                             70 ;src/victory.c:34: music = g_music_sfx;
   288F 3A EA 9D      [13]   71 	ld	a,(#_g_music_sfx + 0)
   2892 32 83 A0      [13]   72 	ld	(#_music + 0),a
                             73 ;src/victory.c:35: g_music_sfx = false;
   2895 21 EA 9D      [10]   74 	ld	hl,#_g_music_sfx + 0
   2898 36 00         [10]   75 	ld	(hl), #0x00
                             76 ;src/victory.c:36: StopMusic();
   289A C5            [11]   77 	push	bc
   289B CD 4F 69      [17]   78 	call	_StopMusic
   289E CD CB 32      [17]   79 	call	_v_clr_scr
   28A1 CD 06 34      [17]   80 	call	_v_reset_pal
   28A4 CD 4B 32      [17]   81 	call	_v_blk_scr
   28A7 CD CB 32      [17]   82 	call	_v_clr_scr
   28AA CD 99 2A      [17]   83 	call	_c_draw_victory
   28AD C1            [10]   84 	pop	bc
                             85 ;src/victory.c:49: y = wd_loc.y;
   28AE 3A 68 2A      [13]   86 	ld	a,(#_wd_loc + 1)
                             87 ;src/victory.c:50: v_print(g_strings[110], wd_loc.x, y * LINE_P_H, FONT_WHITE);
   28B1 DD 77 FF      [19]   88 	ld	-1 (ix), a
   28B4 5F            [ 4]   89 	ld	e, a
   28B5 87            [ 4]   90 	add	a, a
   28B6 83            [ 4]   91 	add	a, e
   28B7 87            [ 4]   92 	add	a, a
   28B8 DD 77 FE      [19]   93 	ld	-2 (ix), a
   28BB 21 67 2A      [10]   94 	ld	hl, #_wd_loc + 0
   28BE 46            [ 7]   95 	ld	b, (hl)
   28BF ED 5B 2E 6A   [20]   96 	ld	de, (#_g_strings + 220)
   28C3 C5            [11]   97 	push	bc
   28C4 3E 02         [ 7]   98 	ld	a, #0x02
   28C6 F5            [11]   99 	push	af
   28C7 33            [ 6]  100 	inc	sp
   28C8 DD 7E FE      [19]  101 	ld	a, -2 (ix)
   28CB F5            [11]  102 	push	af
   28CC 33            [ 6]  103 	inc	sp
   28CD C5            [11]  104 	push	bc
   28CE 33            [ 6]  105 	inc	sp
   28CF D5            [11]  106 	push	de
   28D0 CD 68 33      [17]  107 	call	_v_print
   28D3 F1            [10]  108 	pop	af
   28D4 F1            [10]  109 	pop	af
   28D5 33            [ 6]  110 	inc	sp
   28D6 C1            [10]  111 	pop	bc
                            112 ;src/victory.c:51: y = y + 2;
   28D7 DD 5E FF      [19]  113 	ld	e, -1 (ix)
   28DA 1C            [ 4]  114 	inc	e
   28DB 1C            [ 4]  115 	inc	e
                            116 ;src/victory.c:52: v_print(g_strings[111], wd_loc.x, y * LINE_P_H, FONT_WHITE);
   28DC 7B            [ 4]  117 	ld	a, e
   28DD 87            [ 4]  118 	add	a, a
   28DE 83            [ 4]  119 	add	a, e
   28DF 87            [ 4]  120 	add	a, a
   28E0 DD 77 FE      [19]  121 	ld	-2 (ix), a
   28E3 21 67 2A      [10]  122 	ld	hl, #_wd_loc + 0
   28E6 46            [ 7]  123 	ld	b, (hl)
   28E7 ED 5B 30 6A   [20]  124 	ld	de, (#_g_strings + 222)
   28EB C5            [11]  125 	push	bc
   28EC 3E 02         [ 7]  126 	ld	a, #0x02
   28EE F5            [11]  127 	push	af
   28EF 33            [ 6]  128 	inc	sp
   28F0 DD 7E FE      [19]  129 	ld	a, -2 (ix)
   28F3 F5            [11]  130 	push	af
   28F4 33            [ 6]  131 	inc	sp
   28F5 C5            [11]  132 	push	bc
   28F6 33            [ 6]  133 	inc	sp
   28F7 D5            [11]  134 	push	de
   28F8 CD 68 33      [17]  135 	call	_v_print
   28FB F1            [10]  136 	pop	af
   28FC F1            [10]  137 	pop	af
   28FD 33            [ 6]  138 	inc	sp
   28FE C1            [10]  139 	pop	bc
                            140 ;src/victory.c:54: y = yh_loc.y;
   28FF 3A 6A 2A      [13]  141 	ld	a,(#_yh_loc + 1)
                            142 ;src/victory.c:55: v_print(g_strings[112], yh_loc.x, y * LINE_P_H, FONT_WHITE);
   2902 DD 77 FE      [19]  143 	ld	-2 (ix), a
   2905 5F            [ 4]  144 	ld	e, a
   2906 87            [ 4]  145 	add	a, a
   2907 83            [ 4]  146 	add	a, e
   2908 87            [ 4]  147 	add	a, a
   2909 DD 77 FF      [19]  148 	ld	-1 (ix), a
   290C 21 69 2A      [10]  149 	ld	hl, #_yh_loc + 0
   290F 46            [ 7]  150 	ld	b, (hl)
   2910 ED 5B 32 6A   [20]  151 	ld	de, (#_g_strings + 224)
   2914 C5            [11]  152 	push	bc
   2915 3E 02         [ 7]  153 	ld	a, #0x02
   2917 F5            [11]  154 	push	af
   2918 33            [ 6]  155 	inc	sp
   2919 DD 7E FF      [19]  156 	ld	a, -1 (ix)
   291C F5            [11]  157 	push	af
   291D 33            [ 6]  158 	inc	sp
   291E C5            [11]  159 	push	bc
   291F 33            [ 6]  160 	inc	sp
   2920 D5            [11]  161 	push	de
   2921 CD 68 33      [17]  162 	call	_v_print
   2924 F1            [10]  163 	pop	af
   2925 F1            [10]  164 	pop	af
   2926 33            [ 6]  165 	inc	sp
   2927 C1            [10]  166 	pop	bc
                            167 ;src/victory.c:56: y = y + 2;
   2928 DD 34 FE      [23]  168 	inc	-2 (ix)
   292B DD 34 FE      [23]  169 	inc	-2 (ix)
                            170 ;src/victory.c:57: v_print(g_strings[113], yh_loc.x, y * LINE_P_H, FONT_WHITE);
   292E DD 7E FE      [19]  171 	ld	a, -2 (ix)
   2931 5F            [ 4]  172 	ld	e, a
   2932 87            [ 4]  173 	add	a, a
   2933 83            [ 4]  174 	add	a, e
   2934 87            [ 4]  175 	add	a, a
   2935 DD 77 FF      [19]  176 	ld	-1 (ix), a
   2938 21 69 2A      [10]  177 	ld	hl, #_yh_loc + 0
   293B 46            [ 7]  178 	ld	b, (hl)
   293C ED 5B 34 6A   [20]  179 	ld	de, (#_g_strings + 226)
   2940 C5            [11]  180 	push	bc
   2941 3E 02         [ 7]  181 	ld	a, #0x02
   2943 F5            [11]  182 	push	af
   2944 33            [ 6]  183 	inc	sp
   2945 DD 7E FF      [19]  184 	ld	a, -1 (ix)
   2948 F5            [11]  185 	push	af
   2949 33            [ 6]  186 	inc	sp
   294A C5            [11]  187 	push	bc
   294B 33            [ 6]  188 	inc	sp
   294C D5            [11]  189 	push	de
   294D CD 68 33      [17]  190 	call	_v_print
   2950 F1            [10]  191 	pop	af
   2951 F1            [10]  192 	pop	af
   2952 33            [ 6]  193 	inc	sp
   2953 C1            [10]  194 	pop	bc
                            195 ;src/victory.c:58: y = y + 2;
   2954 DD 34 FE      [23]  196 	inc	-2 (ix)
   2957 DD 34 FE      [23]  197 	inc	-2 (ix)
                            198 ;src/victory.c:59: v_print(g_strings[114], yh_loc.x, y * LINE_P_H, FONT_WHITE);
   295A DD 7E FE      [19]  199 	ld	a, -2 (ix)
   295D 5F            [ 4]  200 	ld	e, a
   295E 87            [ 4]  201 	add	a, a
   295F 83            [ 4]  202 	add	a, e
   2960 87            [ 4]  203 	add	a, a
   2961 DD 77 FF      [19]  204 	ld	-1 (ix), a
   2964 21 69 2A      [10]  205 	ld	hl, #_yh_loc + 0
   2967 46            [ 7]  206 	ld	b, (hl)
   2968 ED 5B 36 6A   [20]  207 	ld	de, (#_g_strings + 228)
   296C C5            [11]  208 	push	bc
   296D 3E 02         [ 7]  209 	ld	a, #0x02
   296F F5            [11]  210 	push	af
   2970 33            [ 6]  211 	inc	sp
   2971 DD 7E FF      [19]  212 	ld	a, -1 (ix)
   2974 F5            [11]  213 	push	af
   2975 33            [ 6]  214 	inc	sp
   2976 C5            [11]  215 	push	bc
   2977 33            [ 6]  216 	inc	sp
   2978 D5            [11]  217 	push	de
   2979 CD 68 33      [17]  218 	call	_v_print
   297C F1            [10]  219 	pop	af
   297D F1            [10]  220 	pop	af
   297E 33            [ 6]  221 	inc	sp
   297F C1            [10]  222 	pop	bc
                            223 ;src/victory.c:60: y = y + 2;
   2980 DD 7E FE      [19]  224 	ld	a, -2 (ix)
   2983 C6 02         [ 7]  225 	add	a, #0x02
                            226 ;src/victory.c:61: v_print(g_strings[115], yh_loc.x, y * LINE_P_H, FONT_WHITE);
   2985 DD 77 FD      [19]  227 	ld	-3 (ix), a
   2988 5F            [ 4]  228 	ld	e, a
   2989 87            [ 4]  229 	add	a, a
   298A 83            [ 4]  230 	add	a, e
   298B 87            [ 4]  231 	add	a, a
   298C DD 77 FE      [19]  232 	ld	-2 (ix), a
   298F 21 69 2A      [10]  233 	ld	hl, #_yh_loc + 0
   2992 46            [ 7]  234 	ld	b, (hl)
   2993 ED 5B 38 6A   [20]  235 	ld	de, (#_g_strings + 230)
   2997 C5            [11]  236 	push	bc
   2998 3E 02         [ 7]  237 	ld	a, #0x02
   299A F5            [11]  238 	push	af
   299B 33            [ 6]  239 	inc	sp
   299C DD 7E FE      [19]  240 	ld	a, -2 (ix)
   299F F5            [11]  241 	push	af
   29A0 33            [ 6]  242 	inc	sp
   29A1 C5            [11]  243 	push	bc
   29A2 33            [ 6]  244 	inc	sp
   29A3 D5            [11]  245 	push	de
   29A4 CD 68 33      [17]  246 	call	_v_print
   29A7 F1            [10]  247 	pop	af
   29A8 F1            [10]  248 	pop	af
   29A9 33            [ 6]  249 	inc	sp
   29AA C1            [10]  250 	pop	bc
                            251 ;src/victory.c:62: y = y + 4;
   29AB DD 7E FD      [19]  252 	ld	a, -3 (ix)
   29AE C6 04         [ 7]  253 	add	a, #0x04
                            254 ;src/victory.c:63: v_print(g_strings[116], yh_loc.x, y * LINE_P_H, FONT_WHITE);
   29B0 DD 77 FE      [19]  255 	ld	-2 (ix), a
   29B3 5F            [ 4]  256 	ld	e, a
   29B4 87            [ 4]  257 	add	a, a
   29B5 83            [ 4]  258 	add	a, e
   29B6 87            [ 4]  259 	add	a, a
   29B7 DD 77 FF      [19]  260 	ld	-1 (ix), a
   29BA 21 69 2A      [10]  261 	ld	hl, #_yh_loc + 0
   29BD 46            [ 7]  262 	ld	b, (hl)
   29BE ED 5B 3A 6A   [20]  263 	ld	de, (#_g_strings + 232)
   29C2 C5            [11]  264 	push	bc
   29C3 3E 02         [ 7]  265 	ld	a, #0x02
   29C5 F5            [11]  266 	push	af
   29C6 33            [ 6]  267 	inc	sp
   29C7 DD 7E FF      [19]  268 	ld	a, -1 (ix)
   29CA F5            [11]  269 	push	af
   29CB 33            [ 6]  270 	inc	sp
   29CC C5            [11]  271 	push	bc
   29CD 33            [ 6]  272 	inc	sp
   29CE D5            [11]  273 	push	de
   29CF CD 68 33      [17]  274 	call	_v_print
   29D2 F1            [10]  275 	pop	af
   29D3 F1            [10]  276 	pop	af
   29D4 33            [ 6]  277 	inc	sp
   29D5 C1            [10]  278 	pop	bc
                            279 ;src/victory.c:64: y = y + 2;
   29D6 DD 5E FE      [19]  280 	ld	e, -2 (ix)
   29D9 1C            [ 4]  281 	inc	e
   29DA 1C            [ 4]  282 	inc	e
                            283 ;src/victory.c:65: v_print(g_strings[117], yh_loc.x, y * LINE_P_H, FONT_WHITE);
   29DB 7B            [ 4]  284 	ld	a, e
   29DC 87            [ 4]  285 	add	a, a
   29DD 83            [ 4]  286 	add	a, e
   29DE 87            [ 4]  287 	add	a, a
   29DF DD 77 FE      [19]  288 	ld	-2 (ix), a
   29E2 21 69 2A      [10]  289 	ld	hl, #_yh_loc + 0
   29E5 46            [ 7]  290 	ld	b, (hl)
   29E6 ED 5B 3C 6A   [20]  291 	ld	de, (#_g_strings + 234)
   29EA C5            [11]  292 	push	bc
   29EB 3E 02         [ 7]  293 	ld	a, #0x02
   29ED F5            [11]  294 	push	af
   29EE 33            [ 6]  295 	inc	sp
   29EF DD 7E FE      [19]  296 	ld	a, -2 (ix)
   29F2 F5            [11]  297 	push	af
   29F3 33            [ 6]  298 	inc	sp
   29F4 C5            [11]  299 	push	bc
   29F5 33            [ 6]  300 	inc	sp
   29F6 D5            [11]  301 	push	de
   29F7 CD 68 33      [17]  302 	call	_v_print
   29FA F1            [10]  303 	pop	af
   29FB F1            [10]  304 	pop	af
   29FC 33            [ 6]  305 	inc	sp
   29FD C1            [10]  306 	pop	bc
                            307 ;src/victory.c:67: y = co_loc.y;
   29FE 3A 6C 2A      [13]  308 	ld	a, (#_co_loc+1)
                            309 ;src/victory.c:68: v_print(g_strings[118], yh_loc.x, y * LINE_P_H, FONT_WHITE);
   2A01 DD 77 FE      [19]  310 	ld	-2 (ix), a
   2A04 5F            [ 4]  311 	ld	e, a
   2A05 87            [ 4]  312 	add	a, a
   2A06 83            [ 4]  313 	add	a, e
   2A07 87            [ 4]  314 	add	a, a
   2A08 DD 77 FF      [19]  315 	ld	-1 (ix), a
   2A0B 21 69 2A      [10]  316 	ld	hl, #_yh_loc + 0
   2A0E 46            [ 7]  317 	ld	b, (hl)
   2A0F ED 5B 3E 6A   [20]  318 	ld	de, (#_g_strings + 236)
   2A13 C5            [11]  319 	push	bc
   2A14 3E 02         [ 7]  320 	ld	a, #0x02
   2A16 F5            [11]  321 	push	af
   2A17 33            [ 6]  322 	inc	sp
   2A18 DD 7E FF      [19]  323 	ld	a, -1 (ix)
   2A1B F5            [11]  324 	push	af
   2A1C 33            [ 6]  325 	inc	sp
   2A1D C5            [11]  326 	push	bc
   2A1E 33            [ 6]  327 	inc	sp
   2A1F D5            [11]  328 	push	de
   2A20 CD 68 33      [17]  329 	call	_v_print
   2A23 F1            [10]  330 	pop	af
   2A24 F1            [10]  331 	pop	af
   2A25 33            [ 6]  332 	inc	sp
   2A26 C1            [10]  333 	pop	bc
                            334 ;src/victory.c:69: y = y + 2;
   2A27 DD 5E FE      [19]  335 	ld	e, -2 (ix)
   2A2A 1C            [ 4]  336 	inc	e
   2A2B 1C            [ 4]  337 	inc	e
                            338 ;src/victory.c:70: v_print(g_strings[119], yh_loc.x, y * LINE_P_H, FONT_WHITE);
   2A2C 7B            [ 4]  339 	ld	a, e
   2A2D 87            [ 4]  340 	add	a, a
   2A2E 83            [ 4]  341 	add	a, e
   2A2F 87            [ 4]  342 	add	a, a
   2A30 DD 77 FE      [19]  343 	ld	-2 (ix), a
   2A33 21 69 2A      [10]  344 	ld	hl, #_yh_loc + 0
   2A36 46            [ 7]  345 	ld	b, (hl)
   2A37 ED 5B 40 6A   [20]  346 	ld	de, (#_g_strings + 238)
   2A3B C5            [11]  347 	push	bc
   2A3C 3E 02         [ 7]  348 	ld	a, #0x02
   2A3E F5            [11]  349 	push	af
   2A3F 33            [ 6]  350 	inc	sp
   2A40 DD 7E FE      [19]  351 	ld	a, -2 (ix)
   2A43 F5            [11]  352 	push	af
   2A44 33            [ 6]  353 	inc	sp
   2A45 C5            [11]  354 	push	bc
   2A46 33            [ 6]  355 	inc	sp
   2A47 D5            [11]  356 	push	de
   2A48 CD 68 33      [17]  357 	call	_v_print
   2A4B F1            [10]  358 	pop	af
   2A4C F1            [10]  359 	pop	af
   2A4D 33            [ 6]  360 	inc	sp
   2A4E CD 2C 34      [17]  361 	call	_v_reset_pal_v
   2A51 C1            [10]  362 	pop	bc
                            363 ;src/victory.c:76: while (!kp) {
   2A52                     364 00101$:
   2A52 CB 41         [ 8]  365 	bit	0, c
   2A54 20 0C         [12]  366 	jr	NZ,00104$
                            367 ;src/victory.c:79: cpct_scanKeyboard();
   2A56 CD 2C 92      [17]  368 	call	_cpct_scanKeyboard
                            369 ;src/victory.c:80: kp = cpct_isAnyKeyPressed();
   2A59 CD 60 90      [17]  370 	call	_cpct_isAnyKeyPressed
   2A5C AF            [ 4]  371 	xor	a, a
   2A5D BD            [ 4]  372 	cp	a, l
   2A5E 17            [ 4]  373 	rla
   2A5F 4F            [ 4]  374 	ld	c, a
   2A60 18 F0         [12]  375 	jr	00101$
   2A62                     376 00104$:
   2A62 DD F9         [10]  377 	ld	sp, ix
   2A64 DD E1         [14]  378 	pop	ix
   2A66 C9            [10]  379 	ret
   2A67                     380 _wd_loc:
   2A67 36                  381 	.db #0x36	; 54	'6'
   2A68 04                  382 	.db #0x04	; 4
   2A69                     383 _yh_loc:
   2A69 36                  384 	.db #0x36	; 54	'6'
   2A6A 0B                  385 	.db #0x0b	; 11
   2A6B                     386 _co_loc:
   2A6B 36                  387 	.db #0x36	; 54	'6'
   2A6C 1C                  388 	.db #0x1c	; 28
                            389 ;src/victory.c:85: bool c_can_continue(void) {
                            390 ;	---------------------------------
                            391 ; Function c_can_continue
                            392 ; ---------------------------------
   2A6D                     393 _c_can_continue::
                            394 ;src/victory.c:89: while (!proceed) {
   2A6D                     395 00105$:
                            396 ;src/victory.c:91: cpct_scanKeyboard();
   2A6D CD 2C 92      [17]  397 	call	_cpct_scanKeyboard
                            398 ;src/victory.c:92: if (cpct_isKeyPressed(Key_Y))
   2A70 21 05 08      [10]  399 	ld	hl, #0x0805
   2A73 CD 16 8D      [17]  400 	call	_cpct_isKeyPressed
   2A76 7D            [ 4]  401 	ld	a, l
   2A77 B7            [ 4]  402 	or	a, a
   2A78 28 03         [12]  403 	jr	Z,00102$
                            404 ;src/victory.c:93: return true;
   2A7A 2E 01         [ 7]  405 	ld	l, #0x01
   2A7C C9            [10]  406 	ret
   2A7D                     407 00102$:
                            408 ;src/victory.c:94: if (cpct_isKeyPressed(Key_N))
   2A7D 21 05 40      [10]  409 	ld	hl, #0x4005
   2A80 CD 16 8D      [17]  410 	call	_cpct_isKeyPressed
   2A83 7D            [ 4]  411 	ld	a, l
   2A84 B7            [ 4]  412 	or	a, a
   2A85 28 E6         [12]  413 	jr	Z,00105$
                            414 ;src/victory.c:95: return false;
   2A87 2E 00         [ 7]  415 	ld	l, #0x00
   2A89 C9            [10]  416 	ret
                            417 ;src/victory.c:100: void c_scr_stop(void) {
                            418 ;	---------------------------------
                            419 ; Function c_scr_stop
                            420 ; ---------------------------------
   2A8A                     421 _c_scr_stop::
                            422 ;src/victory.c:102: v_wipe_scr(true);
   2A8A 3E 01         [ 7]  423 	ld	a, #0x01
   2A8C F5            [11]  424 	push	af
   2A8D 33            [ 6]  425 	inc	sp
   2A8E CD 74 32      [17]  426 	call	_v_wipe_scr
   2A91 33            [ 6]  427 	inc	sp
                            428 ;src/victory.c:104: g_music_sfx = music;
   2A92 3A 83 A0      [13]  429 	ld	a,(#_music + 0)
   2A95 32 EA 9D      [13]  430 	ld	(#_g_music_sfx + 0),a
   2A98 C9            [10]  431 	ret
                            432 ;src/victory.c:108: static void c_draw_victory(void) {
                            433 ;	---------------------------------
                            434 ; Function c_draw_victory
                            435 ; ---------------------------------
   2A99                     436 _c_draw_victory:
                            437 ;src/victory.c:111: cpct_zx7b_decrunch_s(VIDEO_MEM_END, img_victory_end);
   2A99 21 6E 66      [10]  438 	ld	hl, #(_img_victory + 0x1150)
   2A9C E5            [11]  439 	push	hl
   2A9D 21 FF FF      [10]  440 	ld	hl, #0xffff
   2AA0 E5            [11]  441 	push	hl
   2AA1 CD EB 90      [17]  442 	call	_cpct_zx7b_decrunch_s
   2AA4 C9            [10]  443 	ret
                            444 	.area _CODE
                            445 	.area _INITIALIZER
                            446 	.area _CABS (ABS)
