                              1 ;--------------------------------------------------------
                              2 ; File Created by SDCC : free open source ANSI-C Compiler
                              3 ; Version 3.6.8 #9946 (Linux)
                              4 ;--------------------------------------------------------
                              5 	.module hiscore
                              6 	.optsdcc -mz80
                              7 	
                              8 ;--------------------------------------------------------
                              9 ; Public variables in this module
                             10 ;--------------------------------------------------------
                             11 	.globl _v_reset_timers
                             12 	.globl _v_interrupt
                             13 	.globl _v_draw_logo
                             14 	.globl _v_print_n
                             15 	.globl _v_print
                             16 	.globl _v_print_c
                             17 	.globl _v_wipe_scr
                             18 	.globl _v_clr_scr
                             19 	.globl _v_reset_pal
                             20 	.globl _v_blk_scr
                             21 	.globl _u_get_width
                             22 	.globl _u_sort_hiscores
                             23 	.globl _cpct_waitVSYNC
                             24 	.globl _cpct_getKeypressedAsASCII
                             25 	.globl _cpct_isAnyKeyPressed
                             26 	.globl _cpct_isKeyPressed
                             27 	.globl _cpct_scanKeyboard
                             28 	.globl _cpct_removeInterruptHandler
                             29 	.globl _cpct_setInterruptHandler
                             30 	.globl _h_start
                             31 	.globl _h_enter_start
                             32 	.globl _h_stop
                             33 	.globl _h_insert
                             34 ;--------------------------------------------------------
                             35 ; special function registers
                             36 ;--------------------------------------------------------
                             37 ;--------------------------------------------------------
                             38 ; ram data
                             39 ;--------------------------------------------------------
                             40 	.area _DATA
                             41 ;--------------------------------------------------------
                             42 ; ram data
                             43 ;--------------------------------------------------------
                             44 	.area _INITIALIZED
                             45 ;--------------------------------------------------------
                             46 ; absolute external ram data
                             47 ;--------------------------------------------------------
                             48 	.area _DABS (ABS)
                             49 ;--------------------------------------------------------
                             50 ; global & static initialisations
                             51 ;--------------------------------------------------------
                             52 	.area _HOME
                             53 	.area _GSINIT
                             54 	.area _GSFINAL
                             55 	.area _GSINIT
                             56 ;--------------------------------------------------------
                             57 ; Home
                             58 ;--------------------------------------------------------
                             59 	.area _HOME
                             60 	.area _HOME
                             61 ;--------------------------------------------------------
                             62 ; code
                             63 ;--------------------------------------------------------
                             64 	.area _CODE
                             65 ;src/hiscore.c:30: void h_start(void) {
                             66 ;	---------------------------------
                             67 ; Function h_start
                             68 ; ---------------------------------
   1C77                      69 _h_start::
   1C77 3B            [ 6]   70 	dec	sp
                             71 ;src/hiscore.c:32: bool kp = false;
   1C78 FD 21 00 00   [14]   72 	ld	iy, #0
   1C7C FD 39         [15]   73 	add	iy, sp
   1C7E FD 36 00 00   [19]   74 	ld	0 (iy), #0x00
                             75 ;src/hiscore.c:35: v_blk_scr();
   1C82 CD 4B 32      [17]   76 	call	_v_blk_scr
                             77 ;src/hiscore.c:36: v_clr_scr();
   1C85 CD CB 32      [17]   78 	call	_v_clr_scr
                             79 ;src/hiscore.c:39: v_draw_logo();
   1C88 CD 0C 32      [17]   80 	call	_v_draw_logo
                             81 ;src/hiscore.c:40: h_draw_hiscores();
   1C8B CD 93 1F      [17]   82 	call	_h_draw_hiscores
                             83 ;src/hiscore.c:41: v_reset_pal();
   1C8E CD 06 34      [17]   84 	call	_v_reset_pal
                             85 ;src/hiscore.c:43: v_reset_timers();
   1C91 CD A4 34      [17]   86 	call	_v_reset_timers
                             87 ;src/hiscore.c:44: cpct_waitVSYNC();
   1C94 CD E3 90      [17]   88 	call	_cpct_waitVSYNC
                             89 ;src/hiscore.c:45: cpct_setInterruptHandler(v_interrupt);
   1C97 21 B4 34      [10]   90 	ld	hl, #_v_interrupt
   1C9A CD 81 92      [17]   91 	call	_cpct_setInterruptHandler
                             92 ;src/hiscore.c:48: while (!kp)
   1C9D                      93 00101$:
   1C9D 21 00 00      [10]   94 	ld	hl, #0+0
   1CA0 39            [11]   95 	add	hl, sp
   1CA1 CB 46         [12]   96 	bit	0, (hl)
   1CA3 20 0B         [12]   97 	jr	NZ,00104$
                             98 ;src/hiscore.c:49: kp = cpct_isAnyKeyPressed();
   1CA5 CD 60 90      [17]   99 	call	_cpct_isAnyKeyPressed
   1CA8 AF            [ 4]  100 	xor	a, a
   1CA9 BD            [ 4]  101 	cp	a, l
   1CAA 17            [ 4]  102 	rla
   1CAB 33            [ 6]  103 	inc	sp
   1CAC F5            [11]  104 	push	af
   1CAD 33            [ 6]  105 	inc	sp
   1CAE 18 ED         [12]  106 	jr	00101$
   1CB0                     107 00104$:
   1CB0 33            [ 6]  108 	inc	sp
   1CB1 C9            [10]  109 	ret
   1CB2                     110 _title_loc:
   1CB2 01                  111 	.db #0x01	; 1
   1CB3 08                  112 	.db #0x08	; 8
   1CB4                     113 _scores_loc:
   1CB4 12                  114 	.db #0x12	; 18
   1CB5 0B                  115 	.db #0x0b	; 11
   1CB6                     116 _key_loc:
   1CB6 01                  117 	.db #0x01	; 1
   1CB7 20                  118 	.db #0x20	; 32
   1CB8                     119 _cg_loc:
   1CB8 00                  120 	.db #0x00	; 0
   1CB9 0B                  121 	.db #0x0b	; 11
   1CBA                     122 _ei_loc:
   1CBA 00                  123 	.db #0x00	; 0
   1CBB 13                  124 	.db #0x13	; 19
                            125 ;src/hiscore.c:53: void h_enter_start(void) {
                            126 ;	---------------------------------
                            127 ; Function h_enter_start
                            128 ; ---------------------------------
   1CBC                     129 _h_enter_start::
   1CBC DD E5         [15]  130 	push	ix
   1CBE DD 21 00 00   [14]  131 	ld	ix,#0
   1CC2 DD 39         [15]  132 	add	ix,sp
   1CC4 21 F2 FF      [10]  133 	ld	hl, #-14
   1CC7 39            [11]  134 	add	hl, sp
   1CC8 F9            [ 6]  135 	ld	sp, hl
                            136 ;src/hiscore.c:55: u8 y = cg_loc.y * LINE_P_H;
   1CC9 3A B9 1C      [13]  137 	ld	a, (#(_cg_loc + 0x0001) + 0)
   1CCC 4F            [ 4]  138 	ld	c, a
   1CCD 87            [ 4]  139 	add	a, a
   1CCE 81            [ 4]  140 	add	a, c
   1CCF 87            [ 4]  141 	add	a, a
   1CD0 DD 77 FB      [19]  142 	ld	-5 (ix), a
                            143 ;src/hiscore.c:56: char name[4] = "", key;
   1CD3 21 00 00      [10]  144 	ld	hl, #0x0000
   1CD6 39            [11]  145 	add	hl, sp
   1CD7 DD 75 FE      [19]  146 	ld	-2 (ix), l
   1CDA DD 74 FF      [19]  147 	ld	-1 (ix), h
   1CDD 36 00         [10]  148 	ld	(hl), #0x00
   1CDF DD 4E FE      [19]  149 	ld	c,-2 (ix)
   1CE2 DD 46 FF      [19]  150 	ld	b,-1 (ix)
   1CE5 03            [ 6]  151 	inc	bc
   1CE6 AF            [ 4]  152 	xor	a, a
   1CE7 02            [ 7]  153 	ld	(bc), a
   1CE8 DD 4E FE      [19]  154 	ld	c,-2 (ix)
   1CEB DD 46 FF      [19]  155 	ld	b,-1 (ix)
   1CEE 03            [ 6]  156 	inc	bc
   1CEF 03            [ 6]  157 	inc	bc
   1CF0 AF            [ 4]  158 	xor	a, a
   1CF1 02            [ 7]  159 	ld	(bc), a
   1CF2 DD 7E FE      [19]  160 	ld	a, -2 (ix)
   1CF5 C6 03         [ 7]  161 	add	a, #0x03
   1CF7 DD 77 FC      [19]  162 	ld	-4 (ix), a
   1CFA DD 7E FF      [19]  163 	ld	a, -1 (ix)
   1CFD CE 00         [ 7]  164 	adc	a, #0x00
   1CFF DD 77 FD      [19]  165 	ld	-3 (ix), a
   1D02 DD 6E FC      [19]  166 	ld	l,-4 (ix)
   1D05 DD 66 FD      [19]  167 	ld	h,-3 (ix)
   1D08 36 00         [10]  168 	ld	(hl), #0x00
                            169 ;src/hiscore.c:57: u8 len = 0;
   1D0A DD 36 F6 00   [19]  170 	ld	-10 (ix), #0x00
                            171 ;src/hiscore.c:58: u16 count = 0;
   1D0E DD 36 F7 00   [19]  172 	ld	-9 (ix), #0x00
   1D12 DD 36 F8 00   [19]  173 	ld	-8 (ix), #0x00
                            174 ;src/hiscore.c:61: if (g_current_score > g_hiscores[0].score) {
   1D16 ED 4B FE 9F   [20]  175 	ld	bc, (#(_g_hiscores + 0x0004) + 0)
   1D1A ED 5B 00 A0   [20]  176 	ld	de, (#(_g_hiscores + 0x0004) + 2)
   1D1E 79            [ 4]  177 	ld	a, c
   1D1F FD 21 66 A0   [14]  178 	ld	iy, #_g_current_score
   1D23 FD 96 00      [19]  179 	sub	a, 0 (iy)
   1D26 78            [ 4]  180 	ld	a, b
   1D27 FD 9E 01      [19]  181 	sbc	a, 1 (iy)
   1D2A 7B            [ 4]  182 	ld	a, e
   1D2B FD 9E 02      [19]  183 	sbc	a, 2 (iy)
   1D2E 7A            [ 4]  184 	ld	a, d
   1D2F FD 9E 03      [19]  185 	sbc	a, 3 (iy)
   1D32 D2 8F 1E      [10]  186 	jp	NC, 00119$
                            187 ;src/hiscore.c:64: v_blk_scr();
   1D35 CD 4B 32      [17]  188 	call	_v_blk_scr
                            189 ;src/hiscore.c:65: v_clr_scr();
   1D38 CD CB 32      [17]  190 	call	_v_clr_scr
                            191 ;src/hiscore.c:67: cpct_waitVSYNC();
   1D3B CD E3 90      [17]  192 	call	_cpct_waitVSYNC
                            193 ;src/hiscore.c:69: v_print_c(g_strings[100], y, FONT_RED);
   1D3E ED 4B 1A 6A   [20]  194 	ld	bc, (#_g_strings + 200)
   1D42 AF            [ 4]  195 	xor	a, a
   1D43 F5            [11]  196 	push	af
   1D44 33            [ 6]  197 	inc	sp
   1D45 DD 7E FB      [19]  198 	ld	a, -5 (ix)
   1D48 F5            [11]  199 	push	af
   1D49 33            [ 6]  200 	inc	sp
   1D4A C5            [11]  201 	push	bc
   1D4B CD DC 32      [17]  202 	call	_v_print_c
   1D4E F1            [10]  203 	pop	af
   1D4F F1            [10]  204 	pop	af
                            205 ;src/hiscore.c:70: v_print_c(g_strings[101], y += (LINE_P_H * 3), FONT_BLUE);
   1D50 DD 7E FB      [19]  206 	ld	a, -5 (ix)
   1D53 C6 12         [ 7]  207 	add	a, #0x12
   1D55 47            [ 4]  208 	ld	b, a
   1D56 48            [ 4]  209 	ld	c, b
   1D57 ED 5B 1C 6A   [20]  210 	ld	de, (#_g_strings + 202)
   1D5B C5            [11]  211 	push	bc
   1D5C 3E 01         [ 7]  212 	ld	a, #0x01
   1D5E F5            [11]  213 	push	af
   1D5F 33            [ 6]  214 	inc	sp
   1D60 C5            [11]  215 	push	bc
   1D61 33            [ 6]  216 	inc	sp
   1D62 D5            [11]  217 	push	de
   1D63 CD DC 32      [17]  218 	call	_v_print_c
   1D66 F1            [10]  219 	pop	af
   1D67 F1            [10]  220 	pop	af
   1D68 C1            [10]  221 	pop	bc
                            222 ;src/hiscore.c:71: v_print_c(g_strings[102], y += (LINE_P_H * 2), FONT_BLUE);
   1D69 79            [ 4]  223 	ld	a, c
   1D6A C6 0C         [ 7]  224 	add	a, #0x0c
   1D6C 57            [ 4]  225 	ld	d, a
   1D6D ED 4B 1E 6A   [20]  226 	ld	bc, (#_g_strings + 204)
   1D71 3E 01         [ 7]  227 	ld	a, #0x01
   1D73 F5            [11]  228 	push	af
   1D74 33            [ 6]  229 	inc	sp
   1D75 D5            [11]  230 	push	de
   1D76 33            [ 6]  231 	inc	sp
   1D77 C5            [11]  232 	push	bc
   1D78 CD DC 32      [17]  233 	call	_v_print_c
   1D7B F1            [10]  234 	pop	af
   1D7C F1            [10]  235 	pop	af
                            236 ;src/hiscore.c:72: v_reset_pal();
   1D7D CD 06 34      [17]  237 	call	_v_reset_pal
                            238 ;src/hiscore.c:75: y = ei_loc.y * LINE_P_H;
   1D80 3A BB 1C      [13]  239 	ld	a, (#(_ei_loc + 0x0001) + 0)
   1D83 4F            [ 4]  240 	ld	c, a
   1D84 87            [ 4]  241 	add	a, a
   1D85 81            [ 4]  242 	add	a, c
   1D86 87            [ 4]  243 	add	a, a
   1D87 DD 77 FB      [19]  244 	ld	-5 (ix), a
                            245 ;src/hiscore.c:76: while (len <= 2) {
   1D8A DD 7E FE      [19]  246 	ld	a, -2 (ix)
   1D8D DD 77 F9      [19]  247 	ld	-7 (ix), a
   1D90 DD 7E FF      [19]  248 	ld	a, -1 (ix)
   1D93 DD 77 FA      [19]  249 	ld	-6 (ix), a
   1D96                     250 00113$:
   1D96 3E 02         [ 7]  251 	ld	a, #0x02
   1D98 DD 96 F6      [19]  252 	sub	a, -10 (ix)
   1D9B DA 4C 1E      [10]  253 	jp	C, 00115$
                            254 ;src/hiscore.c:78: if (count % 200 == 0) {
   1D9E 21 C8 00      [10]  255 	ld	hl, #0x00c8
   1DA1 E5            [11]  256 	push	hl
   1DA2 DD 6E F7      [19]  257 	ld	l,-9 (ix)
   1DA5 DD 66 F8      [19]  258 	ld	h,-8 (ix)
   1DA8 E5            [11]  259 	push	hl
   1DA9 CD 48 8E      [17]  260 	call	__moduint
   1DAC F1            [10]  261 	pop	af
   1DAD F1            [10]  262 	pop	af
   1DAE 5D            [ 4]  263 	ld	e, l
   1DAF 7C            [ 4]  264 	ld	a, h
   1DB0 B3            [ 4]  265 	or	a,e
   1DB1 20 79         [12]  266 	jr	NZ,00110$
                            267 ;src/hiscore.c:80: cpct_waitVSYNC();
   1DB3 CD E3 90      [17]  268 	call	_cpct_waitVSYNC
                            269 ;src/hiscore.c:81: v_print(g_strings[103], 36, y, FONT_WHITE);
   1DB6 ED 4B 20 6A   [20]  270 	ld	bc, (#_g_strings + 206)
   1DBA 3E 02         [ 7]  271 	ld	a, #0x02
   1DBC F5            [11]  272 	push	af
   1DBD 33            [ 6]  273 	inc	sp
   1DBE DD 56 FB      [19]  274 	ld	d, -5 (ix)
   1DC1 1E 24         [ 7]  275 	ld	e,#0x24
   1DC3 D5            [11]  276 	push	de
   1DC4 C5            [11]  277 	push	bc
   1DC5 CD 68 33      [17]  278 	call	_v_print
   1DC8 F1            [10]  279 	pop	af
   1DC9 F1            [10]  280 	pop	af
   1DCA 33            [ 6]  281 	inc	sp
                            282 ;src/hiscore.c:82: v_print(name, 36, y, FONT_WHITE);
   1DCB DD 4E F9      [19]  283 	ld	c,-7 (ix)
   1DCE DD 46 FA      [19]  284 	ld	b,-6 (ix)
   1DD1 3E 02         [ 7]  285 	ld	a, #0x02
   1DD3 F5            [11]  286 	push	af
   1DD4 33            [ 6]  287 	inc	sp
   1DD5 DD 56 FB      [19]  288 	ld	d, -5 (ix)
   1DD8 1E 24         [ 7]  289 	ld	e,#0x24
   1DDA D5            [11]  290 	push	de
   1DDB C5            [11]  291 	push	bc
   1DDC CD 68 33      [17]  292 	call	_v_print
   1DDF F1            [10]  293 	pop	af
   1DE0 F1            [10]  294 	pop	af
   1DE1 33            [ 6]  295 	inc	sp
                            296 ;src/hiscore.c:85: cpct_scanKeyboard();
   1DE2 CD 2C 92      [17]  297 	call	_cpct_scanKeyboard
                            298 ;src/hiscore.c:88: if (cpct_isKeyPressed(Key_Del) && (len > 0)) {
   1DE5 21 09 80      [10]  299 	ld	hl, #0x8009
   1DE8 CD 16 8D      [17]  300 	call	_cpct_isKeyPressed
   1DEB 7D            [ 4]  301 	ld	a, l
   1DEC B7            [ 4]  302 	or	a, a
   1DED 28 1A         [12]  303 	jr	Z,00106$
   1DEF DD 7E F6      [19]  304 	ld	a, -10 (ix)
   1DF2 B7            [ 4]  305 	or	a, a
   1DF3 28 14         [12]  306 	jr	Z,00106$
                            307 ;src/hiscore.c:89: --len;
   1DF5 DD 35 F6      [23]  308 	dec	-10 (ix)
                            309 ;src/hiscore.c:90: name[len] = '\0';
   1DF8 DD 7E FE      [19]  310 	ld	a, -2 (ix)
   1DFB DD 86 F6      [19]  311 	add	a, -10 (ix)
   1DFE 4F            [ 4]  312 	ld	c, a
   1DFF DD 7E FF      [19]  313 	ld	a, -1 (ix)
   1E02 CE 00         [ 7]  314 	adc	a, #0x00
   1E04 47            [ 4]  315 	ld	b, a
   1E05 AF            [ 4]  316 	xor	a, a
   1E06 02            [ 7]  317 	ld	(bc), a
   1E07 18 23         [12]  318 	jr	00110$
   1E09                     319 00106$:
                            320 ;src/hiscore.c:92: key = cpct_getKeypressedAsASCII();
   1E09 CD 32 8F      [17]  321 	call	_cpct_getKeypressedAsASCII
   1E0C 4D            [ 4]  322 	ld	c, l
                            323 ;src/hiscore.c:93: if ((key != 0) && (key >= 65) &&
   1E0D 79            [ 4]  324 	ld	a, c
   1E0E B7            [ 4]  325 	or	a, a
   1E0F 28 1B         [12]  326 	jr	Z,00110$
   1E11 79            [ 4]  327 	ld	a, c
   1E12 D6 41         [ 7]  328 	sub	a, #0x41
   1E14 38 16         [12]  329 	jr	C,00110$
                            330 ;src/hiscore.c:94: (key <= 122)) {
   1E16 3E 7A         [ 7]  331 	ld	a, #0x7a
   1E18 91            [ 4]  332 	sub	a, c
   1E19 38 11         [12]  333 	jr	C,00110$
                            334 ;src/hiscore.c:96: name[len] = key;
   1E1B DD 7E FE      [19]  335 	ld	a, -2 (ix)
   1E1E DD 86 F6      [19]  336 	add	a, -10 (ix)
   1E21 6F            [ 4]  337 	ld	l, a
   1E22 DD 7E FF      [19]  338 	ld	a, -1 (ix)
   1E25 CE 00         [ 7]  339 	adc	a, #0x00
   1E27 67            [ 4]  340 	ld	h, a
   1E28 71            [ 7]  341 	ld	(hl), c
                            342 ;src/hiscore.c:97: ++len;
   1E29 DD 34 F6      [23]  343 	inc	-10 (ix)
   1E2C                     344 00110$:
                            345 ;src/hiscore.c:102: ++count;
   1E2C DD 34 F7      [23]  346 	inc	-9 (ix)
   1E2F 20 03         [12]  347 	jr	NZ,00166$
   1E31 DD 34 F8      [23]  348 	inc	-8 (ix)
   1E34                     349 00166$:
                            350 ;src/hiscore.c:104: if (count > 10000)
   1E34 3E 10         [ 7]  351 	ld	a, #0x10
   1E36 DD BE F7      [19]  352 	cp	a, -9 (ix)
   1E39 3E 27         [ 7]  353 	ld	a, #0x27
   1E3B DD 9E F8      [19]  354 	sbc	a, -8 (ix)
   1E3E D2 96 1D      [10]  355 	jp	NC, 00113$
                            356 ;src/hiscore.c:105: count = 0;
   1E41 DD 36 F7 00   [19]  357 	ld	-9 (ix), #0x00
   1E45 DD 36 F8 00   [19]  358 	ld	-8 (ix), #0x00
   1E49 C3 96 1D      [10]  359 	jp	00113$
   1E4C                     360 00115$:
                            361 ;src/hiscore.c:113: name[3] = '\0';
   1E4C DD 6E FC      [19]  362 	ld	l,-4 (ix)
   1E4F DD 66 FD      [19]  363 	ld	h,-3 (ix)
   1E52 36 00         [10]  364 	ld	(hl), #0x00
                            365 ;src/hiscore.c:114: if (g_current_score > g_hiscores[0].score) {
   1E54 ED 4B FE 9F   [20]  366 	ld	bc, (#(_g_hiscores + 0x0004) + 0)
   1E58 ED 5B 00 A0   [20]  367 	ld	de, (#(_g_hiscores + 0x0004) + 2)
   1E5C 79            [ 4]  368 	ld	a, c
   1E5D FD 21 66 A0   [14]  369 	ld	iy, #_g_current_score
   1E61 FD 96 00      [19]  370 	sub	a, 0 (iy)
   1E64 78            [ 4]  371 	ld	a, b
   1E65 FD 9E 01      [19]  372 	sbc	a, 1 (iy)
   1E68 7B            [ 4]  373 	ld	a, e
   1E69 FD 9E 02      [19]  374 	sbc	a, 2 (iy)
   1E6C 7A            [ 4]  375 	ld	a, d
   1E6D FD 9E 03      [19]  376 	sbc	a, 3 (iy)
   1E70 30 1D         [12]  377 	jr	NC,00119$
                            378 ;src/hiscore.c:115: h_insert(name, g_current_score, 0);
   1E72 DD 4E FE      [19]  379 	ld	c,-2 (ix)
   1E75 DD 46 FF      [19]  380 	ld	b,-1 (ix)
   1E78 AF            [ 4]  381 	xor	a, a
   1E79 F5            [11]  382 	push	af
   1E7A 33            [ 6]  383 	inc	sp
   1E7B 2A 68 A0      [16]  384 	ld	hl, (_g_current_score + 2)
   1E7E E5            [11]  385 	push	hl
   1E7F 2A 66 A0      [16]  386 	ld	hl, (_g_current_score)
   1E82 E5            [11]  387 	push	hl
   1E83 C5            [11]  388 	push	bc
   1E84 CD AF 1E      [17]  389 	call	_h_insert
   1E87 21 07 00      [10]  390 	ld	hl, #7
   1E8A 39            [11]  391 	add	hl, sp
   1E8B F9            [ 6]  392 	ld	sp, hl
                            393 ;src/hiscore.c:116: u_sort_hiscores();
   1E8C CD A9 2F      [17]  394 	call	_u_sort_hiscores
   1E8F                     395 00119$:
                            396 ;src/hiscore.c:120: v_wipe_scr(true);
   1E8F 3E 01         [ 7]  397 	ld	a, #0x01
   1E91 F5            [11]  398 	push	af
   1E92 33            [ 6]  399 	inc	sp
   1E93 CD 74 32      [17]  400 	call	_v_wipe_scr
   1E96 DD F9         [10]  401 	ld	sp,ix
   1E98 DD E1         [14]  402 	pop	ix
   1E9A C9            [10]  403 	ret
                            404 ;src/hiscore.c:124: void h_stop(void) {
                            405 ;	---------------------------------
                            406 ; Function h_stop
                            407 ; ---------------------------------
   1E9B                     408 _h_stop::
                            409 ;src/hiscore.c:126: v_wipe_scr(true);
   1E9B 3E 01         [ 7]  410 	ld	a, #0x01
   1E9D F5            [11]  411 	push	af
   1E9E 33            [ 6]  412 	inc	sp
   1E9F CD 74 32      [17]  413 	call	_v_wipe_scr
   1EA2 33            [ 6]  414 	inc	sp
                            415 ;src/hiscore.c:127: v_blk_scr();
   1EA3 CD 4B 32      [17]  416 	call	_v_blk_scr
                            417 ;src/hiscore.c:128: v_clr_scr();
   1EA6 CD CB 32      [17]  418 	call	_v_clr_scr
                            419 ;src/hiscore.c:129: cpct_removeInterruptHandler();
   1EA9 CD 85 8C      [17]  420 	call	_cpct_removeInterruptHandler
                            421 ;src/hiscore.c:130: v_reset_timers();
   1EAC C3 A4 34      [10]  422 	jp  _v_reset_timers
                            423 ;src/hiscore.c:134: void h_insert(const char *initials, const u32 score, const u8 pos) {
                            424 ;	---------------------------------
                            425 ; Function h_insert
                            426 ; ---------------------------------
   1EAF                     427 _h_insert::
   1EAF DD E5         [15]  428 	push	ix
   1EB1 DD 21 00 00   [14]  429 	ld	ix,#0
   1EB5 DD 39         [15]  430 	add	ix,sp
                            431 ;src/hiscore.c:136: g_hiscores[pos].score = score;
   1EB7 01 FA 9F      [10]  432 	ld	bc, #_g_hiscores+0
   1EBA DD 5E 0A      [19]  433 	ld	e,10 (ix)
   1EBD 16 00         [ 7]  434 	ld	d,#0x00
   1EBF 6B            [ 4]  435 	ld	l, e
   1EC0 62            [ 4]  436 	ld	h, d
   1EC1 29            [11]  437 	add	hl, hl
   1EC2 29            [11]  438 	add	hl, hl
   1EC3 29            [11]  439 	add	hl, hl
   1EC4 19            [11]  440 	add	hl, de
   1EC5 09            [11]  441 	add	hl,bc
   1EC6 4D            [ 4]  442 	ld	c, l
   1EC7 44            [ 4]  443 	ld	b, h
   1EC8 21 04 00      [10]  444 	ld	hl, #0x0004
   1ECB 09            [11]  445 	add	hl,bc
   1ECC EB            [ 4]  446 	ex	de,hl
   1ECD C5            [11]  447 	push	bc
   1ECE 21 08 00      [10]  448 	ld	hl, #0x0008
   1ED1 39            [11]  449 	add	hl, sp
   1ED2 01 04 00      [10]  450 	ld	bc, #0x0004
   1ED5 ED B0         [21]  451 	ldir
   1ED7 C1            [10]  452 	pop	bc
                            453 ;src/hiscore.c:137: strcpy(g_hiscores[pos].initials, initials);
   1ED8 59            [ 4]  454 	ld	e, c
   1ED9 50            [ 4]  455 	ld	d, b
   1EDA C5            [11]  456 	push	bc
   1EDB DD 6E 04      [19]  457 	ld	l,4 (ix)
   1EDE DD 66 05      [19]  458 	ld	h,5 (ix)
   1EE1 AF            [ 4]  459 	xor	a, a
   1EE2                     460 00103$:
   1EE2 BE            [ 7]  461 	cp	a, (hl)
   1EE3 ED A0         [16]  462 	ldi
   1EE5 20 FB         [12]  463 	jr	NZ, 00103$
   1EE7 C1            [10]  464 	pop	bc
                            465 ;src/hiscore.c:138: g_hiscores[pos].width = u_get_width(score);
   1EE8 21 08 00      [10]  466 	ld	hl, #0x0008
   1EEB 09            [11]  467 	add	hl, bc
   1EEC E5            [11]  468 	push	hl
   1EED DD 6E 08      [19]  469 	ld	l,8 (ix)
   1EF0 DD 66 09      [19]  470 	ld	h,9 (ix)
   1EF3 E5            [11]  471 	push	hl
   1EF4 DD 6E 06      [19]  472 	ld	l,6 (ix)
   1EF7 DD 66 07      [19]  473 	ld	h,7 (ix)
   1EFA E5            [11]  474 	push	hl
   1EFB CD F5 2A      [17]  475 	call	_u_get_width
   1EFE F1            [10]  476 	pop	af
   1EFF F1            [10]  477 	pop	af
   1F00 4D            [ 4]  478 	ld	c, l
   1F01 E1            [10]  479 	pop	hl
   1F02 71            [ 7]  480 	ld	(hl), c
   1F03 DD E1         [14]  481 	pop	ix
   1F05 C9            [10]  482 	ret
                            483 ;src/hiscore.c:142: static bool h_check(void) {
                            484 ;	---------------------------------
                            485 ; Function h_check
                            486 ; ---------------------------------
   1F06                     487 _h_check:
   1F06 DD E5         [15]  488 	push	ix
   1F08 DD 21 00 00   [14]  489 	ld	ix,#0
   1F0C DD 39         [15]  490 	add	ix,sp
   1F0E F5            [11]  491 	push	af
   1F0F F5            [11]  492 	push	af
   1F10 3B            [ 6]  493 	dec	sp
                            494 ;src/hiscore.c:144: u32 min = g_hiscores[0].score;
   1F11 ED 4B FE 9F   [20]  495 	ld	bc, (#_g_hiscores + 4)
   1F15 ED 5B 00 A0   [20]  496 	ld	de, (#_g_hiscores + 6)
                            497 ;src/hiscore.c:147: for (u8 i = 1; i < 10; i++) {
   1F19 DD 36 FB 01   [19]  498 	ld	-5 (ix), #0x01
   1F1D                     499 00105$:
   1F1D DD 7E FB      [19]  500 	ld	a, -5 (ix)
   1F20 D6 0A         [ 7]  501 	sub	a, #0x0a
   1F22 30 52         [12]  502 	jr	NC,00103$
                            503 ;src/hiscore.c:148: if (g_hiscores[i].score < min)
   1F24 D5            [11]  504 	push	de
   1F25 DD 5E FB      [19]  505 	ld	e,-5 (ix)
   1F28 16 00         [ 7]  506 	ld	d,#0x00
   1F2A 6B            [ 4]  507 	ld	l, e
   1F2B 62            [ 4]  508 	ld	h, d
   1F2C 29            [11]  509 	add	hl, hl
   1F2D 29            [11]  510 	add	hl, hl
   1F2E 29            [11]  511 	add	hl, hl
   1F2F 19            [11]  512 	add	hl, de
   1F30 D1            [10]  513 	pop	de
   1F31 FD 21 FA 9F   [14]  514 	ld	iy, #_g_hiscores
   1F35 C5            [11]  515 	push	bc
   1F36 4D            [ 4]  516 	ld	c, l
   1F37 44            [ 4]  517 	ld	b, h
   1F38 FD 09         [15]  518 	add	iy, bc
   1F3A C1            [10]  519 	pop	bc
   1F3B FD 7E 04      [19]  520 	ld	a, 4 (iy)
   1F3E DD 77 FC      [19]  521 	ld	-4 (ix), a
   1F41 FD 7E 05      [19]  522 	ld	a, 5 (iy)
   1F44 DD 77 FD      [19]  523 	ld	-3 (ix), a
   1F47 FD 7E 06      [19]  524 	ld	a, 6 (iy)
   1F4A DD 77 FE      [19]  525 	ld	-2 (ix), a
   1F4D FD 7E 07      [19]  526 	ld	a, 7 (iy)
   1F50 DD 77 FF      [19]  527 	ld	-1 (ix), a
   1F53 DD 7E FC      [19]  528 	ld	a, -4 (ix)
   1F56 91            [ 4]  529 	sub	a, c
   1F57 DD 7E FD      [19]  530 	ld	a, -3 (ix)
   1F5A 98            [ 4]  531 	sbc	a, b
   1F5B DD 7E FE      [19]  532 	ld	a, -2 (ix)
   1F5E 9B            [ 4]  533 	sbc	a, e
   1F5F DD 7E FF      [19]  534 	ld	a, -1 (ix)
   1F62 9A            [ 4]  535 	sbc	a, d
   1F63 30 0C         [12]  536 	jr	NC,00106$
                            537 ;src/hiscore.c:149: min = g_hiscores[i].score;
   1F65 DD 4E FC      [19]  538 	ld	c, -4 (ix)
   1F68 DD 46 FD      [19]  539 	ld	b, -3 (ix)
   1F6B DD 5E FE      [19]  540 	ld	e, -2 (ix)
   1F6E DD 56 FF      [19]  541 	ld	d, -1 (ix)
   1F71                     542 00106$:
                            543 ;src/hiscore.c:147: for (u8 i = 1; i < 10; i++) {
   1F71 DD 34 FB      [23]  544 	inc	-5 (ix)
   1F74 18 A7         [12]  545 	jr	00105$
   1F76                     546 00103$:
                            547 ;src/hiscore.c:152: return g_current_score > min;
   1F76 79            [ 4]  548 	ld	a, c
   1F77 FD 21 66 A0   [14]  549 	ld	iy, #_g_current_score
   1F7B FD 96 00      [19]  550 	sub	a, 0 (iy)
   1F7E 78            [ 4]  551 	ld	a, b
   1F7F FD 9E 01      [19]  552 	sbc	a, 1 (iy)
   1F82 7B            [ 4]  553 	ld	a, e
   1F83 FD 9E 02      [19]  554 	sbc	a, 2 (iy)
   1F86 7A            [ 4]  555 	ld	a, d
   1F87 FD 9E 03      [19]  556 	sbc	a, 3 (iy)
   1F8A 3E 00         [ 7]  557 	ld	a, #0x00
   1F8C 17            [ 4]  558 	rla
   1F8D 6F            [ 4]  559 	ld	l, a
   1F8E DD F9         [10]  560 	ld	sp, ix
   1F90 DD E1         [14]  561 	pop	ix
   1F92 C9            [10]  562 	ret
                            563 ;src/hiscore.c:156: static void h_draw_hiscores(void) {
                            564 ;	---------------------------------
                            565 ; Function h_draw_hiscores
                            566 ; ---------------------------------
   1F93                     567 _h_draw_hiscores:
   1F93 DD E5         [15]  568 	push	ix
   1F95 DD 21 00 00   [14]  569 	ld	ix,#0
   1F99 DD 39         [15]  570 	add	ix,sp
   1F9B 21 F6 FF      [10]  571 	ld	hl, #-10
   1F9E 39            [11]  572 	add	hl, sp
   1F9F F9            [ 6]  573 	ld	sp, hl
                            574 ;src/hiscore.c:158: u8 y = scores_loc.y * LINE_P_H;
   1FA0 3A B5 1C      [13]  575 	ld	a, (#_scores_loc + 1)
   1FA3 4F            [ 4]  576 	ld	c, a
   1FA4 87            [ 4]  577 	add	a, a
   1FA5 81            [ 4]  578 	add	a, c
   1FA6 87            [ 4]  579 	add	a, a
   1FA7 4F            [ 4]  580 	ld	c, a
                            581 ;src/hiscore.c:162: v_print_c(g_strings[29], title_loc.y * LINE_P_H, FONT_RED);
   1FA8 3A B3 1C      [13]  582 	ld	a, (#(_title_loc + 0x0001) + 0)
   1FAB 5F            [ 4]  583 	ld	e, a
   1FAC 87            [ 4]  584 	add	a, a
   1FAD 83            [ 4]  585 	add	a, e
   1FAE 87            [ 4]  586 	add	a, a
   1FAF 47            [ 4]  587 	ld	b, a
   1FB0 ED 5B 8C 69   [20]  588 	ld	de, (#_g_strings + 58)
   1FB4 C5            [11]  589 	push	bc
   1FB5 AF            [ 4]  590 	xor	a, a
   1FB6 F5            [11]  591 	push	af
   1FB7 33            [ 6]  592 	inc	sp
   1FB8 C5            [11]  593 	push	bc
   1FB9 33            [ 6]  594 	inc	sp
   1FBA D5            [11]  595 	push	de
   1FBB CD DC 32      [17]  596 	call	_v_print_c
   1FBE F1            [10]  597 	pop	af
   1FBF F1            [10]  598 	pop	af
   1FC0 C1            [10]  599 	pop	bc
                            600 ;src/hiscore.c:165: for (int i = 9; i >= 0; i--) {
   1FC1 21 09 00      [10]  601 	ld	hl, #0x0009
   1FC4 E3            [19]  602 	ex	(sp), hl
   1FC5                     603 00103$:
   1FC5 DD CB F7 7E   [20]  604 	bit	7, -9 (ix)
   1FC9 C2 AD 20      [10]  605 	jp	NZ, 00101$
                            606 ;src/hiscore.c:169: v_print(g_hiscores[i].initials, scores_loc.x, y, FONT_BLUE);
   1FCC 21 B4 1C      [10]  607 	ld	hl, #_scores_loc + 0
   1FCF 46            [ 7]  608 	ld	b, (hl)
   1FD0 D1            [10]  609 	pop	de
   1FD1 D5            [11]  610 	push	de
   1FD2 6B            [ 4]  611 	ld	l, e
   1FD3 62            [ 4]  612 	ld	h, d
   1FD4 29            [11]  613 	add	hl, hl
   1FD5 29            [11]  614 	add	hl, hl
   1FD6 29            [11]  615 	add	hl, hl
   1FD7 19            [11]  616 	add	hl, de
   1FD8 EB            [ 4]  617 	ex	de,hl
   1FD9 21 FA 9F      [10]  618 	ld	hl, #_g_hiscores
   1FDC 19            [11]  619 	add	hl,de
   1FDD DD 75 F8      [19]  620 	ld	-8 (ix), l
   1FE0 DD 74 F9      [19]  621 	ld	-7 (ix), h
   1FE3 EB            [ 4]  622 	ex	de,hl
   1FE4 C5            [11]  623 	push	bc
   1FE5 3E 01         [ 7]  624 	ld	a, #0x01
   1FE7 F5            [11]  625 	push	af
   1FE8 33            [ 6]  626 	inc	sp
   1FE9 79            [ 4]  627 	ld	a, c
   1FEA F5            [11]  628 	push	af
   1FEB 33            [ 6]  629 	inc	sp
   1FEC C5            [11]  630 	push	bc
   1FED 33            [ 6]  631 	inc	sp
   1FEE D5            [11]  632 	push	de
   1FEF CD 68 33      [17]  633 	call	_v_print
   1FF2 F1            [10]  634 	pop	af
   1FF3 F1            [10]  635 	pop	af
   1FF4 33            [ 6]  636 	inc	sp
   1FF5 C1            [10]  637 	pop	bc
                            638 ;src/hiscore.c:170: v_print(g_strings[27], scores_loc.x + 7, y, FONT_BLUE);
   1FF6 3A B4 1C      [13]  639 	ld	a, (#_scores_loc + 0)
   1FF9 C6 07         [ 7]  640 	add	a, #0x07
   1FFB 47            [ 4]  641 	ld	b, a
   1FFC ED 5B 88 69   [20]  642 	ld	de, (#_g_strings + 54)
   2000 C5            [11]  643 	push	bc
   2001 3E 01         [ 7]  644 	ld	a, #0x01
   2003 F5            [11]  645 	push	af
   2004 33            [ 6]  646 	inc	sp
   2005 79            [ 4]  647 	ld	a, c
   2006 F5            [11]  648 	push	af
   2007 33            [ 6]  649 	inc	sp
   2008 C5            [11]  650 	push	bc
   2009 33            [ 6]  651 	inc	sp
   200A D5            [11]  652 	push	de
   200B CD 68 33      [17]  653 	call	_v_print
   200E F1            [10]  654 	pop	af
   200F F1            [10]  655 	pop	af
   2010 33            [ 6]  656 	inc	sp
   2011 C1            [10]  657 	pop	bc
                            658 ;src/hiscore.c:171: v_print(g_strings[28], scores_loc.x + 23, y, FONT_BLUE);
   2012 3A B4 1C      [13]  659 	ld	a, (#_scores_loc + 0)
   2015 C6 17         [ 7]  660 	add	a, #0x17
   2017 47            [ 4]  661 	ld	b, a
   2018 ED 5B 8A 69   [20]  662 	ld	de, (#_g_strings + 56)
   201C C5            [11]  663 	push	bc
   201D 3E 01         [ 7]  664 	ld	a, #0x01
   201F F5            [11]  665 	push	af
   2020 33            [ 6]  666 	inc	sp
   2021 79            [ 4]  667 	ld	a, c
   2022 F5            [11]  668 	push	af
   2023 33            [ 6]  669 	inc	sp
   2024 C5            [11]  670 	push	bc
   2025 33            [ 6]  671 	inc	sp
   2026 D5            [11]  672 	push	de
   2027 CD 68 33      [17]  673 	call	_v_print
   202A F1            [10]  674 	pop	af
   202B F1            [10]  675 	pop	af
   202C 33            [ 6]  676 	inc	sp
   202D C1            [10]  677 	pop	bc
                            678 ;src/hiscore.c:173: (scores_loc.x + 43) - (g_hiscores[i].width * 2), y,
   202E 3A B4 1C      [13]  679 	ld	a, (#_scores_loc + 0)
   2031 C6 2B         [ 7]  680 	add	a, #0x2b
   2033 5F            [ 4]  681 	ld	e, a
   2034 DD 6E F8      [19]  682 	ld	l,-8 (ix)
   2037 DD 66 F9      [19]  683 	ld	h,-7 (ix)
   203A C5            [11]  684 	push	bc
   203B 01 08 00      [10]  685 	ld	bc, #0x0008
   203E 09            [11]  686 	add	hl, bc
   203F C1            [10]  687 	pop	bc
   2040 6E            [ 7]  688 	ld	l, (hl)
   2041 CB 25         [ 8]  689 	sla	l
   2043 7B            [ 4]  690 	ld	a, e
   2044 95            [ 4]  691 	sub	a, l
   2045 47            [ 4]  692 	ld	b, a
                            693 ;src/hiscore.c:172: v_print_n(g_hiscores[i].score,
   2046 D1            [10]  694 	pop	de
   2047 E1            [10]  695 	pop	hl
   2048 E5            [11]  696 	push	hl
   2049 D5            [11]  697 	push	de
   204A 11 04 00      [10]  698 	ld	de, #0x0004
   204D 19            [11]  699 	add	hl, de
   204E 5E            [ 7]  700 	ld	e, (hl)
   204F 23            [ 6]  701 	inc	hl
   2050 56            [ 7]  702 	ld	d, (hl)
   2051 23            [ 6]  703 	inc	hl
   2052 23            [ 6]  704 	inc	hl
   2053 7E            [ 7]  705 	ld	a, (hl)
   2054 2B            [ 6]  706 	dec	hl
   2055 6E            [ 7]  707 	ld	l, (hl)
   2056 67            [ 4]  708 	ld	h, a
   2057 DD 73 F8      [19]  709 	ld	-8 (ix), e
   205A DD 72 F9      [19]  710 	ld	-7 (ix), d
   205D DD 75 FA      [19]  711 	ld	-6 (ix), l
   2060 DD 74 FB      [19]  712 	ld	-5 (ix), h
   2063 DD 36 FC 00   [19]  713 	ld	-4 (ix), #0x00
   2067 DD 36 FD 00   [19]  714 	ld	-3 (ix), #0x00
   206B DD 36 FE 00   [19]  715 	ld	-2 (ix), #0x00
   206F DD 36 FF 00   [19]  716 	ld	-1 (ix), #0x00
   2073 C5            [11]  717 	push	bc
   2074 3E 01         [ 7]  718 	ld	a, #0x01
   2076 F5            [11]  719 	push	af
   2077 33            [ 6]  720 	inc	sp
   2078 79            [ 4]  721 	ld	a, c
   2079 F5            [11]  722 	push	af
   207A 33            [ 6]  723 	inc	sp
   207B C5            [11]  724 	push	bc
   207C 33            [ 6]  725 	inc	sp
   207D DD 66 FF      [19]  726 	ld	h, -1 (ix)
   2080 DD 6E FE      [19]  727 	ld	l, -2 (ix)
   2083 E5            [11]  728 	push	hl
   2084 DD 66 FD      [19]  729 	ld	h, -3 (ix)
   2087 DD 6E FC      [19]  730 	ld	l, -4 (ix)
   208A E5            [11]  731 	push	hl
   208B DD 66 FB      [19]  732 	ld	h, -5 (ix)
   208E DD 6E FA      [19]  733 	ld	l, -6 (ix)
   2091 E5            [11]  734 	push	hl
   2092 DD 66 F9      [19]  735 	ld	h, -7 (ix)
   2095 DD 6E F8      [19]  736 	ld	l, -8 (ix)
   2098 E5            [11]  737 	push	hl
   2099 CD 0E 33      [17]  738 	call	_v_print_n
   209C 21 0B 00      [10]  739 	ld	hl, #11
   209F 39            [11]  740 	add	hl, sp
   20A0 F9            [ 6]  741 	ld	sp, hl
   20A1 C1            [10]  742 	pop	bc
                            743 ;src/hiscore.c:175: y += (LINE_P_H * 2);
   20A2 79            [ 4]  744 	ld	a, c
   20A3 C6 0C         [ 7]  745 	add	a, #0x0c
   20A5 4F            [ 4]  746 	ld	c, a
                            747 ;src/hiscore.c:165: for (int i = 9; i >= 0; i--) {
   20A6 E1            [10]  748 	pop	hl
   20A7 E5            [11]  749 	push	hl
   20A8 2B            [ 6]  750 	dec	hl
   20A9 E3            [19]  751 	ex	(sp), hl
   20AA C3 C5 1F      [10]  752 	jp	00103$
   20AD                     753 00101$:
                            754 ;src/hiscore.c:178: v_print_c(g_strings[49], key_loc.y * LINE_P_H, FONT_RED);
   20AD 3A B7 1C      [13]  755 	ld	a, (#(_key_loc + 0x0001) + 0)
   20B0 4F            [ 4]  756 	ld	c, a
   20B1 87            [ 4]  757 	add	a, a
   20B2 81            [ 4]  758 	add	a, c
   20B3 87            [ 4]  759 	add	a, a
   20B4 47            [ 4]  760 	ld	b, a
   20B5 ED 5B B4 69   [20]  761 	ld	de, (#_g_strings + 98)
   20B9 AF            [ 4]  762 	xor	a, a
   20BA F5            [11]  763 	push	af
   20BB 33            [ 6]  764 	inc	sp
   20BC C5            [11]  765 	push	bc
   20BD 33            [ 6]  766 	inc	sp
   20BE D5            [11]  767 	push	de
   20BF CD DC 32      [17]  768 	call	_v_print_c
   20C2 DD F9         [10]  769 	ld	sp,ix
   20C4 DD E1         [14]  770 	pop	ix
   20C6 C9            [10]  771 	ret
                            772 	.area _CODE
                            773 	.area _INITIALIZER
                            774 	.area _CABS (ABS)
