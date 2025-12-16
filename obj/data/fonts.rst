                              1 ;--------------------------------------------------------
                              2 ; File Created by SDCC : free open source ANSI-C Compiler
                              3 ; Version 3.6.8 #9946 (Linux)
                              4 ;--------------------------------------------------------
                              5 	.module fonts
                              6 	.optsdcc -mz80
                              7 	
                              8 ;--------------------------------------------------------
                              9 ; Public variables in this module
                             10 ;--------------------------------------------------------
                             11 	.globl _font_ts
                             12 	.globl _font_287
                             13 	.globl _font_286
                             14 	.globl _font_285
                             15 	.globl _font_284
                             16 	.globl _font_283
                             17 	.globl _font_282
                             18 	.globl _font_281
                             19 	.globl _font_280
                             20 	.globl _font_279
                             21 	.globl _font_278
                             22 	.globl _font_277
                             23 	.globl _font_276
                             24 	.globl _font_275
                             25 	.globl _font_274
                             26 	.globl _font_273
                             27 	.globl _font_272
                             28 	.globl _font_271
                             29 	.globl _font_270
                             30 	.globl _font_269
                             31 	.globl _font_268
                             32 	.globl _font_267
                             33 	.globl _font_266
                             34 	.globl _font_265
                             35 	.globl _font_264
                             36 	.globl _font_263
                             37 	.globl _font_262
                             38 	.globl _font_261
                             39 	.globl _font_260
                             40 	.globl _font_259
                             41 	.globl _font_258
                             42 	.globl _font_257
                             43 	.globl _font_256
                             44 	.globl _font_255
                             45 	.globl _font_254
                             46 	.globl _font_253
                             47 	.globl _font_252
                             48 	.globl _font_251
                             49 	.globl _font_250
                             50 	.globl _font_249
                             51 	.globl _font_248
                             52 	.globl _font_247
                             53 	.globl _font_246
                             54 	.globl _font_245
                             55 	.globl _font_244
                             56 	.globl _font_243
                             57 	.globl _font_242
                             58 	.globl _font_241
                             59 	.globl _font_240
                             60 	.globl _font_239
                             61 	.globl _font_238
                             62 	.globl _font_237
                             63 	.globl _font_236
                             64 	.globl _font_235
                             65 	.globl _font_234
                             66 	.globl _font_233
                             67 	.globl _font_232
                             68 	.globl _font_231
                             69 	.globl _font_230
                             70 	.globl _font_229
                             71 	.globl _font_228
                             72 	.globl _font_227
                             73 	.globl _font_226
                             74 	.globl _font_225
                             75 	.globl _font_224
                             76 	.globl _font_223
                             77 	.globl _font_222
                             78 	.globl _font_221
                             79 	.globl _font_220
                             80 	.globl _font_219
                             81 	.globl _font_218
                             82 	.globl _font_217
                             83 	.globl _font_216
                             84 	.globl _font_215
                             85 	.globl _font_214
                             86 	.globl _font_213
                             87 	.globl _font_212
                             88 	.globl _font_211
                             89 	.globl _font_210
                             90 	.globl _font_209
                             91 	.globl _font_208
                             92 	.globl _font_207
                             93 	.globl _font_206
                             94 	.globl _font_205
                             95 	.globl _font_204
                             96 	.globl _font_203
                             97 	.globl _font_202
                             98 	.globl _font_201
                             99 	.globl _font_200
                            100 	.globl _font_199
                            101 	.globl _font_198
                            102 	.globl _font_197
                            103 	.globl _font_196
                            104 	.globl _font_195
                            105 	.globl _font_194
                            106 	.globl _font_193
                            107 	.globl _font_192
                            108 	.globl _font_191
                            109 	.globl _font_190
                            110 	.globl _font_189
                            111 	.globl _font_188
                            112 	.globl _font_187
                            113 	.globl _font_186
                            114 	.globl _font_185
                            115 	.globl _font_184
                            116 	.globl _font_183
                            117 	.globl _font_182
                            118 	.globl _font_181
                            119 	.globl _font_180
                            120 	.globl _font_179
                            121 	.globl _font_178
                            122 	.globl _font_177
                            123 	.globl _font_176
                            124 	.globl _font_175
                            125 	.globl _font_174
                            126 	.globl _font_173
                            127 	.globl _font_172
                            128 	.globl _font_171
                            129 	.globl _font_170
                            130 	.globl _font_169
                            131 	.globl _font_168
                            132 	.globl _font_167
                            133 	.globl _font_166
                            134 	.globl _font_165
                            135 	.globl _font_164
                            136 	.globl _font_163
                            137 	.globl _font_162
                            138 	.globl _font_161
                            139 	.globl _font_160
                            140 	.globl _font_159
                            141 	.globl _font_158
                            142 	.globl _font_157
                            143 	.globl _font_156
                            144 	.globl _font_155
                            145 	.globl _font_154
                            146 	.globl _font_153
                            147 	.globl _font_152
                            148 	.globl _font_151
                            149 	.globl _font_150
                            150 	.globl _font_149
                            151 	.globl _font_148
                            152 	.globl _font_147
                            153 	.globl _font_146
                            154 	.globl _font_145
                            155 	.globl _font_144
                            156 	.globl _font_143
                            157 	.globl _font_142
                            158 	.globl _font_141
                            159 	.globl _font_140
                            160 	.globl _font_139
                            161 	.globl _font_138
                            162 	.globl _font_137
                            163 	.globl _font_136
                            164 	.globl _font_135
                            165 	.globl _font_134
                            166 	.globl _font_133
                            167 	.globl _font_132
                            168 	.globl _font_131
                            169 	.globl _font_130
                            170 	.globl _font_129
                            171 	.globl _font_128
                            172 	.globl _font_127
                            173 	.globl _font_126
                            174 	.globl _font_125
                            175 	.globl _font_124
                            176 	.globl _font_123
                            177 	.globl _font_122
                            178 	.globl _font_121
                            179 	.globl _font_120
                            180 	.globl _font_119
                            181 	.globl _font_118
                            182 	.globl _font_117
                            183 	.globl _font_116
                            184 	.globl _font_115
                            185 	.globl _font_114
                            186 	.globl _font_113
                            187 	.globl _font_112
                            188 	.globl _font_111
                            189 	.globl _font_110
                            190 	.globl _font_109
                            191 	.globl _font_108
                            192 	.globl _font_107
                            193 	.globl _font_106
                            194 	.globl _font_105
                            195 	.globl _font_104
                            196 	.globl _font_103
                            197 	.globl _font_102
                            198 	.globl _font_101
                            199 	.globl _font_100
                            200 	.globl _font_099
                            201 	.globl _font_098
                            202 	.globl _font_097
                            203 	.globl _font_096
                            204 	.globl _font_095
                            205 	.globl _font_094
                            206 	.globl _font_093
                            207 	.globl _font_092
                            208 	.globl _font_091
                            209 	.globl _font_090
                            210 	.globl _font_089
                            211 	.globl _font_088
                            212 	.globl _font_087
                            213 	.globl _font_086
                            214 	.globl _font_085
                            215 	.globl _font_084
                            216 	.globl _font_083
                            217 	.globl _font_082
                            218 	.globl _font_081
                            219 	.globl _font_080
                            220 	.globl _font_079
                            221 	.globl _font_078
                            222 	.globl _font_077
                            223 	.globl _font_076
                            224 	.globl _font_075
                            225 	.globl _font_074
                            226 	.globl _font_073
                            227 	.globl _font_072
                            228 	.globl _font_071
                            229 	.globl _font_070
                            230 	.globl _font_069
                            231 	.globl _font_068
                            232 	.globl _font_067
                            233 	.globl _font_066
                            234 	.globl _font_065
                            235 	.globl _font_064
                            236 	.globl _font_063
                            237 	.globl _font_062
                            238 	.globl _font_061
                            239 	.globl _font_060
                            240 	.globl _font_059
                            241 	.globl _font_058
                            242 	.globl _font_057
                            243 	.globl _font_056
                            244 	.globl _font_055
                            245 	.globl _font_054
                            246 	.globl _font_053
                            247 	.globl _font_052
                            248 	.globl _font_051
                            249 	.globl _font_050
                            250 	.globl _font_049
                            251 	.globl _font_048
                            252 	.globl _font_047
                            253 	.globl _font_046
                            254 	.globl _font_045
                            255 	.globl _font_044
                            256 	.globl _font_043
                            257 	.globl _font_042
                            258 	.globl _font_041
                            259 	.globl _font_040
                            260 	.globl _font_039
                            261 	.globl _font_038
                            262 	.globl _font_037
                            263 	.globl _font_036
                            264 	.globl _font_035
                            265 	.globl _font_034
                            266 	.globl _font_033
                            267 	.globl _font_032
                            268 	.globl _font_031
                            269 	.globl _font_030
                            270 	.globl _font_029
                            271 	.globl _font_028
                            272 	.globl _font_027
                            273 	.globl _font_026
                            274 	.globl _font_025
                            275 	.globl _font_024
                            276 	.globl _font_023
                            277 	.globl _font_022
                            278 	.globl _font_021
                            279 	.globl _font_020
                            280 	.globl _font_019
                            281 	.globl _font_018
                            282 	.globl _font_017
                            283 	.globl _font_016
                            284 	.globl _font_015
                            285 	.globl _font_014
                            286 	.globl _font_013
                            287 	.globl _font_012
                            288 	.globl _font_011
                            289 	.globl _font_010
                            290 	.globl _font_009
                            291 	.globl _font_008
                            292 	.globl _font_007
                            293 	.globl _font_006
                            294 	.globl _font_005
                            295 	.globl _font_004
                            296 	.globl _font_003
                            297 	.globl _font_002
                            298 	.globl _font_001
                            299 	.globl _font_000
                            300 ;--------------------------------------------------------
                            301 ; special function registers
                            302 ;--------------------------------------------------------
                            303 ;--------------------------------------------------------
                            304 ; ram data
                            305 ;--------------------------------------------------------
                            306 	.area _DATA
                            307 ;--------------------------------------------------------
                            308 ; ram data
                            309 ;--------------------------------------------------------
                            310 	.area _INITIALIZED
                            311 ;--------------------------------------------------------
                            312 ; absolute external ram data
                            313 ;--------------------------------------------------------
                            314 	.area _DABS (ABS)
                            315 ;--------------------------------------------------------
                            316 ; global & static initialisations
                            317 ;--------------------------------------------------------
                            318 	.area _HOME
                            319 	.area _GSINIT
                            320 	.area _GSFINAL
                            321 	.area _GSINIT
                            322 ;--------------------------------------------------------
                            323 ; Home
                            324 ;--------------------------------------------------------
                            325 	.area _HOME
                            326 	.area _HOME
                            327 ;--------------------------------------------------------
                            328 ; code
                            329 ;--------------------------------------------------------
                            330 	.area _CODE
                            331 	.area _CODE
   41BC                     332 _font_000:
   41BC 00                  333 	.db #0x00	; 0
   41BD 00                  334 	.db #0x00	; 0
   41BE 00                  335 	.db #0x00	; 0
   41BF 00                  336 	.db #0x00	; 0
   41C0 00                  337 	.db #0x00	; 0
   41C1 00                  338 	.db #0x00	; 0
   41C2 00                  339 	.db #0x00	; 0
   41C3 00                  340 	.db #0x00	; 0
   41C4 00                  341 	.db #0x00	; 0
   41C5 00                  342 	.db #0x00	; 0
   41C6 00                  343 	.db #0x00	; 0
   41C7 00                  344 	.db #0x00	; 0
   41C8                     345 _font_001:
   41C8 00                  346 	.db #0x00	; 0
   41C9 00                  347 	.db #0x00	; 0
   41CA 10                  348 	.db #0x10	; 16
   41CB 00                  349 	.db #0x00	; 0
   41CC 10                  350 	.db #0x10	; 16
   41CD 00                  351 	.db #0x00	; 0
   41CE 41                  352 	.db #0x41	; 65	'A'
   41CF 00                  353 	.db #0x00	; 0
   41D0 00                  354 	.db #0x00	; 0
   41D1 00                  355 	.db #0x00	; 0
   41D2 51                  356 	.db #0x51	; 81	'Q'
   41D3 00                  357 	.db #0x00	; 0
   41D4                     358 _font_002:
   41D4 00                  359 	.db #0x00	; 0
   41D5 00                  360 	.db #0x00	; 0
   41D6 20                  361 	.db #0x20	; 32
   41D7 20                  362 	.db #0x20	; 32
   41D8 00                  363 	.db #0x00	; 0
   41D9 00                  364 	.db #0x00	; 0
   41DA 00                  365 	.db #0x00	; 0
   41DB 00                  366 	.db #0x00	; 0
   41DC 00                  367 	.db #0x00	; 0
   41DD 00                  368 	.db #0x00	; 0
   41DE 00                  369 	.db #0x00	; 0
   41DF 00                  370 	.db #0x00	; 0
   41E0                     371 _font_003:
   41E0 00                  372 	.db #0x00	; 0
   41E1 00                  373 	.db #0x00	; 0
   41E2 20                  374 	.db #0x20	; 32
   41E3 20                  375 	.db #0x20	; 32
   41E4 30                  376 	.db #0x30	; 48	'0'
   41E5 20                  377 	.db #0x20	; 32
   41E6 82                  378 	.db #0x82	; 130
   41E7 82                  379 	.db #0x82	; 130
   41E8 C3                  380 	.db #0xc3	; 195
   41E9 82                  381 	.db #0x82	; 130
   41EA A2                  382 	.db #0xa2	; 162
   41EB A2                  383 	.db #0xa2	; 162
   41EC                     384 _font_004:
   41EC 00                  385 	.db #0x00	; 0
   41ED 00                  386 	.db #0x00	; 0
   41EE 10                  387 	.db #0x10	; 16
   41EF 20                  388 	.db #0x20	; 32
   41F0 30                  389 	.db #0x30	; 48	'0'
   41F1 00                  390 	.db #0x00	; 0
   41F2 41                  391 	.db #0x41	; 65	'A'
   41F3 82                  392 	.db #0x82	; 130
   41F4 C3                  393 	.db #0xc3	; 195
   41F5 00                  394 	.db #0x00	; 0
   41F6 51                  395 	.db #0x51	; 81	'Q'
   41F7 00                  396 	.db #0x00	; 0
   41F8                     397 _font_005:
   41F8 00                  398 	.db #0x00	; 0
   41F9 00                  399 	.db #0x00	; 0
   41FA 20                  400 	.db #0x20	; 32
   41FB 20                  401 	.db #0x20	; 32
   41FC 00                  402 	.db #0x00	; 0
   41FD 20                  403 	.db #0x20	; 32
   41FE 41                  404 	.db #0x41	; 65	'A'
   41FF 00                  405 	.db #0x00	; 0
   4200 82                  406 	.db #0x82	; 130
   4201 00                  407 	.db #0x00	; 0
   4202 A2                  408 	.db #0xa2	; 162
   4203 A2                  409 	.db #0xa2	; 162
   4204                     410 _font_006:
   4204 00                  411 	.db #0x00	; 0
   4205 00                  412 	.db #0x00	; 0
   4206 00                  413 	.db #0x00	; 0
   4207 20                  414 	.db #0x20	; 32
   4208 10                  415 	.db #0x10	; 16
   4209 10                  416 	.db #0x10	; 16
   420A 00                  417 	.db #0x00	; 0
   420B 82                  418 	.db #0x82	; 130
   420C 41                  419 	.db #0x41	; 65	'A'
   420D 41                  420 	.db #0x41	; 65	'A'
   420E 00                  421 	.db #0x00	; 0
   420F F3                  422 	.db #0xf3	; 243
   4210                     423 _font_007:
   4210 00                  424 	.db #0x00	; 0
   4211 00                  425 	.db #0x00	; 0
   4212 00                  426 	.db #0x00	; 0
   4213 20                  427 	.db #0x20	; 32
   4214 10                  428 	.db #0x10	; 16
   4215 00                  429 	.db #0x00	; 0
   4216 00                  430 	.db #0x00	; 0
   4217 00                  431 	.db #0x00	; 0
   4218 00                  432 	.db #0x00	; 0
   4219 00                  433 	.db #0x00	; 0
   421A 00                  434 	.db #0x00	; 0
   421B 00                  435 	.db #0x00	; 0
   421C                     436 _font_008:
   421C 00                  437 	.db #0x00	; 0
   421D 00                  438 	.db #0x00	; 0
   421E 00                  439 	.db #0x00	; 0
   421F 20                  440 	.db #0x20	; 32
   4220 10                  441 	.db #0x10	; 16
   4221 00                  442 	.db #0x00	; 0
   4222 41                  443 	.db #0x41	; 65	'A'
   4223 00                  444 	.db #0x00	; 0
   4224 41                  445 	.db #0x41	; 65	'A'
   4225 00                  446 	.db #0x00	; 0
   4226 00                  447 	.db #0x00	; 0
   4227 A2                  448 	.db #0xa2	; 162
   4228                     449 _font_009:
   4228 00                  450 	.db #0x00	; 0
   4229 00                  451 	.db #0x00	; 0
   422A 10                  452 	.db #0x10	; 16
   422B 00                  453 	.db #0x00	; 0
   422C 00                  454 	.db #0x00	; 0
   422D 20                  455 	.db #0x20	; 32
   422E 00                  456 	.db #0x00	; 0
   422F 82                  457 	.db #0x82	; 130
   4230 00                  458 	.db #0x00	; 0
   4231 82                  459 	.db #0x82	; 130
   4232 51                  460 	.db #0x51	; 81	'Q'
   4233 00                  461 	.db #0x00	; 0
   4234                     462 _font_010:
   4234 00                  463 	.db #0x00	; 0
   4235 00                  464 	.db #0x00	; 0
   4236 20                  465 	.db #0x20	; 32
   4237 20                  466 	.db #0x20	; 32
   4238 10                  467 	.db #0x10	; 16
   4239 00                  468 	.db #0x00	; 0
   423A C3                  469 	.db #0xc3	; 195
   423B 82                  470 	.db #0x82	; 130
   423C 41                  471 	.db #0x41	; 65	'A'
   423D 00                  472 	.db #0x00	; 0
   423E A2                  473 	.db #0xa2	; 162
   423F A2                  474 	.db #0xa2	; 162
   4240                     475 _font_011:
   4240 00                  476 	.db #0x00	; 0
   4241 00                  477 	.db #0x00	; 0
   4242 00                  478 	.db #0x00	; 0
   4243 00                  479 	.db #0x00	; 0
   4244 10                  480 	.db #0x10	; 16
   4245 00                  481 	.db #0x00	; 0
   4246 C3                  482 	.db #0xc3	; 195
   4247 82                  483 	.db #0x82	; 130
   4248 41                  484 	.db #0x41	; 65	'A'
   4249 00                  485 	.db #0x00	; 0
   424A 00                  486 	.db #0x00	; 0
   424B 00                  487 	.db #0x00	; 0
   424C                     488 _font_012:
   424C 00                  489 	.db #0x00	; 0
   424D 00                  490 	.db #0x00	; 0
   424E 00                  491 	.db #0x00	; 0
   424F 00                  492 	.db #0x00	; 0
   4250 00                  493 	.db #0x00	; 0
   4251 00                  494 	.db #0x00	; 0
   4252 00                  495 	.db #0x00	; 0
   4253 00                  496 	.db #0x00	; 0
   4254 41                  497 	.db #0x41	; 65	'A'
   4255 00                  498 	.db #0x00	; 0
   4256 A2                  499 	.db #0xa2	; 162
   4257 00                  500 	.db #0x00	; 0
   4258                     501 _font_013:
   4258 00                  502 	.db #0x00	; 0
   4259 00                  503 	.db #0x00	; 0
   425A 00                  504 	.db #0x00	; 0
   425B 00                  505 	.db #0x00	; 0
   425C 00                  506 	.db #0x00	; 0
   425D 00                  507 	.db #0x00	; 0
   425E C3                  508 	.db #0xc3	; 195
   425F 82                  509 	.db #0x82	; 130
   4260 00                  510 	.db #0x00	; 0
   4261 00                  511 	.db #0x00	; 0
   4262 00                  512 	.db #0x00	; 0
   4263 00                  513 	.db #0x00	; 0
   4264                     514 _font_014:
   4264 00                  515 	.db #0x00	; 0
   4265 00                  516 	.db #0x00	; 0
   4266 00                  517 	.db #0x00	; 0
   4267 00                  518 	.db #0x00	; 0
   4268 00                  519 	.db #0x00	; 0
   4269 00                  520 	.db #0x00	; 0
   426A 00                  521 	.db #0x00	; 0
   426B 00                  522 	.db #0x00	; 0
   426C 00                  523 	.db #0x00	; 0
   426D 00                  524 	.db #0x00	; 0
   426E 51                  525 	.db #0x51	; 81	'Q'
   426F 00                  526 	.db #0x00	; 0
   4270                     527 _font_015:
   4270 00                  528 	.db #0x00	; 0
   4271 00                  529 	.db #0x00	; 0
   4272 00                  530 	.db #0x00	; 0
   4273 20                  531 	.db #0x20	; 32
   4274 00                  532 	.db #0x00	; 0
   4275 20                  533 	.db #0x20	; 32
   4276 41                  534 	.db #0x41	; 65	'A'
   4277 00                  535 	.db #0x00	; 0
   4278 82                  536 	.db #0x82	; 130
   4279 00                  537 	.db #0x00	; 0
   427A A2                  538 	.db #0xa2	; 162
   427B 00                  539 	.db #0x00	; 0
   427C                     540 _font_016:
   427C 00                  541 	.db #0x00	; 0
   427D 00                  542 	.db #0x00	; 0
   427E 30                  543 	.db #0x30	; 48	'0'
   427F 20                  544 	.db #0x20	; 32
   4280 20                  545 	.db #0x20	; 32
   4281 20                  546 	.db #0x20	; 32
   4282 82                  547 	.db #0x82	; 130
   4283 82                  548 	.db #0x82	; 130
   4284 82                  549 	.db #0x82	; 130
   4285 82                  550 	.db #0x82	; 130
   4286 F3                  551 	.db #0xf3	; 243
   4287 A2                  552 	.db #0xa2	; 162
   4288                     553 _font_017:
   4288 00                  554 	.db #0x00	; 0
   4289 00                  555 	.db #0x00	; 0
   428A 10                  556 	.db #0x10	; 16
   428B 00                  557 	.db #0x00	; 0
   428C 10                  558 	.db #0x10	; 16
   428D 00                  559 	.db #0x00	; 0
   428E 41                  560 	.db #0x41	; 65	'A'
   428F 00                  561 	.db #0x00	; 0
   4290 41                  562 	.db #0x41	; 65	'A'
   4291 00                  563 	.db #0x00	; 0
   4292 51                  564 	.db #0x51	; 81	'Q'
   4293 00                  565 	.db #0x00	; 0
   4294                     566 _font_018:
   4294 00                  567 	.db #0x00	; 0
   4295 00                  568 	.db #0x00	; 0
   4296 30                  569 	.db #0x30	; 48	'0'
   4297 20                  570 	.db #0x20	; 32
   4298 00                  571 	.db #0x00	; 0
   4299 20                  572 	.db #0x20	; 32
   429A C3                  573 	.db #0xc3	; 195
   429B 82                  574 	.db #0x82	; 130
   429C 82                  575 	.db #0x82	; 130
   429D 00                  576 	.db #0x00	; 0
   429E F3                  577 	.db #0xf3	; 243
   429F A2                  578 	.db #0xa2	; 162
   42A0                     579 _font_019:
   42A0 00                  580 	.db #0x00	; 0
   42A1 00                  581 	.db #0x00	; 0
   42A2 30                  582 	.db #0x30	; 48	'0'
   42A3 20                  583 	.db #0x20	; 32
   42A4 00                  584 	.db #0x00	; 0
   42A5 20                  585 	.db #0x20	; 32
   42A6 41                  586 	.db #0x41	; 65	'A'
   42A7 82                  587 	.db #0x82	; 130
   42A8 00                  588 	.db #0x00	; 0
   42A9 82                  589 	.db #0x82	; 130
   42AA F3                  590 	.db #0xf3	; 243
   42AB A2                  591 	.db #0xa2	; 162
   42AC                     592 _font_020:
   42AC 00                  593 	.db #0x00	; 0
   42AD 00                  594 	.db #0x00	; 0
   42AE 20                  595 	.db #0x20	; 32
   42AF 20                  596 	.db #0x20	; 32
   42B0 20                  597 	.db #0x20	; 32
   42B1 20                  598 	.db #0x20	; 32
   42B2 C3                  599 	.db #0xc3	; 195
   42B3 82                  600 	.db #0x82	; 130
   42B4 00                  601 	.db #0x00	; 0
   42B5 82                  602 	.db #0x82	; 130
   42B6 00                  603 	.db #0x00	; 0
   42B7 A2                  604 	.db #0xa2	; 162
   42B8                     605 _font_021:
   42B8 00                  606 	.db #0x00	; 0
   42B9 00                  607 	.db #0x00	; 0
   42BA 30                  608 	.db #0x30	; 48	'0'
   42BB 20                  609 	.db #0x20	; 32
   42BC 20                  610 	.db #0x20	; 32
   42BD 00                  611 	.db #0x00	; 0
   42BE C3                  612 	.db #0xc3	; 195
   42BF 82                  613 	.db #0x82	; 130
   42C0 00                  614 	.db #0x00	; 0
   42C1 82                  615 	.db #0x82	; 130
   42C2 F3                  616 	.db #0xf3	; 243
   42C3 A2                  617 	.db #0xa2	; 162
   42C4                     618 _font_022:
   42C4 00                  619 	.db #0x00	; 0
   42C5 00                  620 	.db #0x00	; 0
   42C6 30                  621 	.db #0x30	; 48	'0'
   42C7 20                  622 	.db #0x20	; 32
   42C8 20                  623 	.db #0x20	; 32
   42C9 00                  624 	.db #0x00	; 0
   42CA C3                  625 	.db #0xc3	; 195
   42CB 82                  626 	.db #0x82	; 130
   42CC 82                  627 	.db #0x82	; 130
   42CD 82                  628 	.db #0x82	; 130
   42CE F3                  629 	.db #0xf3	; 243
   42CF A2                  630 	.db #0xa2	; 162
   42D0                     631 _font_023:
   42D0 00                  632 	.db #0x00	; 0
   42D1 00                  633 	.db #0x00	; 0
   42D2 30                  634 	.db #0x30	; 48	'0'
   42D3 20                  635 	.db #0x20	; 32
   42D4 00                  636 	.db #0x00	; 0
   42D5 20                  637 	.db #0x20	; 32
   42D6 00                  638 	.db #0x00	; 0
   42D7 82                  639 	.db #0x82	; 130
   42D8 00                  640 	.db #0x00	; 0
   42D9 82                  641 	.db #0x82	; 130
   42DA 00                  642 	.db #0x00	; 0
   42DB A2                  643 	.db #0xa2	; 162
   42DC                     644 _font_024:
   42DC 00                  645 	.db #0x00	; 0
   42DD 00                  646 	.db #0x00	; 0
   42DE 30                  647 	.db #0x30	; 48	'0'
   42DF 20                  648 	.db #0x20	; 32
   42E0 20                  649 	.db #0x20	; 32
   42E1 20                  650 	.db #0x20	; 32
   42E2 C3                  651 	.db #0xc3	; 195
   42E3 82                  652 	.db #0x82	; 130
   42E4 82                  653 	.db #0x82	; 130
   42E5 82                  654 	.db #0x82	; 130
   42E6 F3                  655 	.db #0xf3	; 243
   42E7 A2                  656 	.db #0xa2	; 162
   42E8                     657 _font_025:
   42E8 00                  658 	.db #0x00	; 0
   42E9 00                  659 	.db #0x00	; 0
   42EA 30                  660 	.db #0x30	; 48	'0'
   42EB 20                  661 	.db #0x20	; 32
   42EC 20                  662 	.db #0x20	; 32
   42ED 20                  663 	.db #0x20	; 32
   42EE C3                  664 	.db #0xc3	; 195
   42EF 82                  665 	.db #0x82	; 130
   42F0 00                  666 	.db #0x00	; 0
   42F1 82                  667 	.db #0x82	; 130
   42F2 F3                  668 	.db #0xf3	; 243
   42F3 A2                  669 	.db #0xa2	; 162
   42F4                     670 _font_026:
   42F4 00                  671 	.db #0x00	; 0
   42F5 00                  672 	.db #0x00	; 0
   42F6 00                  673 	.db #0x00	; 0
   42F7 00                  674 	.db #0x00	; 0
   42F8 10                  675 	.db #0x10	; 16
   42F9 00                  676 	.db #0x00	; 0
   42FA 00                  677 	.db #0x00	; 0
   42FB 00                  678 	.db #0x00	; 0
   42FC 41                  679 	.db #0x41	; 65	'A'
   42FD 00                  680 	.db #0x00	; 0
   42FE 00                  681 	.db #0x00	; 0
   42FF 00                  682 	.db #0x00	; 0
   4300                     683 _font_027:
   4300 00                  684 	.db #0x00	; 0
   4301 00                  685 	.db #0x00	; 0
   4302 00                  686 	.db #0x00	; 0
   4303 00                  687 	.db #0x00	; 0
   4304 10                  688 	.db #0x10	; 16
   4305 00                  689 	.db #0x00	; 0
   4306 00                  690 	.db #0x00	; 0
   4307 00                  691 	.db #0x00	; 0
   4308 41                  692 	.db #0x41	; 65	'A'
   4309 00                  693 	.db #0x00	; 0
   430A A2                  694 	.db #0xa2	; 162
   430B 00                  695 	.db #0x00	; 0
   430C                     696 _font_028:
   430C 00                  697 	.db #0x00	; 0
   430D 00                  698 	.db #0x00	; 0
   430E 00                  699 	.db #0x00	; 0
   430F 20                  700 	.db #0x20	; 32
   4310 10                  701 	.db #0x10	; 16
   4311 00                  702 	.db #0x00	; 0
   4312 82                  703 	.db #0x82	; 130
   4313 00                  704 	.db #0x00	; 0
   4314 41                  705 	.db #0x41	; 65	'A'
   4315 00                  706 	.db #0x00	; 0
   4316 00                  707 	.db #0x00	; 0
   4317 A2                  708 	.db #0xa2	; 162
   4318                     709 _font_029:
   4318 00                  710 	.db #0x00	; 0
   4319 00                  711 	.db #0x00	; 0
   431A 00                  712 	.db #0x00	; 0
   431B 00                  713 	.db #0x00	; 0
   431C 30                  714 	.db #0x30	; 48	'0'
   431D 20                  715 	.db #0x20	; 32
   431E 00                  716 	.db #0x00	; 0
   431F 00                  717 	.db #0x00	; 0
   4320 C3                  718 	.db #0xc3	; 195
   4321 82                  719 	.db #0x82	; 130
   4322 00                  720 	.db #0x00	; 0
   4323 00                  721 	.db #0x00	; 0
   4324                     722 _font_030:
   4324 00                  723 	.db #0x00	; 0
   4325 00                  724 	.db #0x00	; 0
   4326 20                  725 	.db #0x20	; 32
   4327 00                  726 	.db #0x00	; 0
   4328 10                  727 	.db #0x10	; 16
   4329 00                  728 	.db #0x00	; 0
   432A 00                  729 	.db #0x00	; 0
   432B 82                  730 	.db #0x82	; 130
   432C 41                  731 	.db #0x41	; 65	'A'
   432D 00                  732 	.db #0x00	; 0
   432E A2                  733 	.db #0xa2	; 162
   432F 00                  734 	.db #0x00	; 0
   4330                     735 _font_031:
   4330 00                  736 	.db #0x00	; 0
   4331 00                  737 	.db #0x00	; 0
   4332 10                  738 	.db #0x10	; 16
   4333 20                  739 	.db #0x20	; 32
   4334 00                  740 	.db #0x00	; 0
   4335 20                  741 	.db #0x20	; 32
   4336 41                  742 	.db #0x41	; 65	'A'
   4337 00                  743 	.db #0x00	; 0
   4338 00                  744 	.db #0x00	; 0
   4339 00                  745 	.db #0x00	; 0
   433A 51                  746 	.db #0x51	; 81	'Q'
   433B 00                  747 	.db #0x00	; 0
   433C                     748 _font_032:
   433C 00                  749 	.db #0x00	; 0
   433D 00                  750 	.db #0x00	; 0
   433E 10                  751 	.db #0x10	; 16
   433F 00                  752 	.db #0x00	; 0
   4340 20                  753 	.db #0x20	; 32
   4341 20                  754 	.db #0x20	; 32
   4342 C3                  755 	.db #0xc3	; 195
   4343 82                  756 	.db #0x82	; 130
   4344 82                  757 	.db #0x82	; 130
   4345 00                  758 	.db #0x00	; 0
   4346 51                  759 	.db #0x51	; 81	'Q'
   4347 A2                  760 	.db #0xa2	; 162
   4348                     761 _font_033:
   4348 00                  762 	.db #0x00	; 0
   4349 00                  763 	.db #0x00	; 0
   434A 30                  764 	.db #0x30	; 48	'0'
   434B 20                  765 	.db #0x20	; 32
   434C 20                  766 	.db #0x20	; 32
   434D 20                  767 	.db #0x20	; 32
   434E C3                  768 	.db #0xc3	; 195
   434F 82                  769 	.db #0x82	; 130
   4350 82                  770 	.db #0x82	; 130
   4351 82                  771 	.db #0x82	; 130
   4352 A2                  772 	.db #0xa2	; 162
   4353 A2                  773 	.db #0xa2	; 162
   4354                     774 _font_034:
   4354 00                  775 	.db #0x00	; 0
   4355 00                  776 	.db #0x00	; 0
   4356 30                  777 	.db #0x30	; 48	'0'
   4357 00                  778 	.db #0x00	; 0
   4358 20                  779 	.db #0x20	; 32
   4359 20                  780 	.db #0x20	; 32
   435A C3                  781 	.db #0xc3	; 195
   435B 00                  782 	.db #0x00	; 0
   435C 82                  783 	.db #0x82	; 130
   435D 82                  784 	.db #0x82	; 130
   435E F3                  785 	.db #0xf3	; 243
   435F 00                  786 	.db #0x00	; 0
   4360                     787 _font_035:
   4360 00                  788 	.db #0x00	; 0
   4361 00                  789 	.db #0x00	; 0
   4362 30                  790 	.db #0x30	; 48	'0'
   4363 20                  791 	.db #0x20	; 32
   4364 20                  792 	.db #0x20	; 32
   4365 00                  793 	.db #0x00	; 0
   4366 82                  794 	.db #0x82	; 130
   4367 00                  795 	.db #0x00	; 0
   4368 82                  796 	.db #0x82	; 130
   4369 00                  797 	.db #0x00	; 0
   436A F3                  798 	.db #0xf3	; 243
   436B A2                  799 	.db #0xa2	; 162
   436C                     800 _font_036:
   436C 00                  801 	.db #0x00	; 0
   436D 00                  802 	.db #0x00	; 0
   436E 30                  803 	.db #0x30	; 48	'0'
   436F 00                  804 	.db #0x00	; 0
   4370 20                  805 	.db #0x20	; 32
   4371 20                  806 	.db #0x20	; 32
   4372 82                  807 	.db #0x82	; 130
   4373 82                  808 	.db #0x82	; 130
   4374 82                  809 	.db #0x82	; 130
   4375 82                  810 	.db #0x82	; 130
   4376 F3                  811 	.db #0xf3	; 243
   4377 00                  812 	.db #0x00	; 0
   4378                     813 _font_037:
   4378 00                  814 	.db #0x00	; 0
   4379 00                  815 	.db #0x00	; 0
   437A 30                  816 	.db #0x30	; 48	'0'
   437B 20                  817 	.db #0x20	; 32
   437C 20                  818 	.db #0x20	; 32
   437D 00                  819 	.db #0x00	; 0
   437E C3                  820 	.db #0xc3	; 195
   437F 00                  821 	.db #0x00	; 0
   4380 82                  822 	.db #0x82	; 130
   4381 00                  823 	.db #0x00	; 0
   4382 F3                  824 	.db #0xf3	; 243
   4383 A2                  825 	.db #0xa2	; 162
   4384                     826 _font_038:
   4384 00                  827 	.db #0x00	; 0
   4385 00                  828 	.db #0x00	; 0
   4386 30                  829 	.db #0x30	; 48	'0'
   4387 20                  830 	.db #0x20	; 32
   4388 20                  831 	.db #0x20	; 32
   4389 00                  832 	.db #0x00	; 0
   438A C3                  833 	.db #0xc3	; 195
   438B 00                  834 	.db #0x00	; 0
   438C 82                  835 	.db #0x82	; 130
   438D 00                  836 	.db #0x00	; 0
   438E A2                  837 	.db #0xa2	; 162
   438F 00                  838 	.db #0x00	; 0
   4390                     839 _font_039:
   4390 00                  840 	.db #0x00	; 0
   4391 00                  841 	.db #0x00	; 0
   4392 30                  842 	.db #0x30	; 48	'0'
   4393 20                  843 	.db #0x20	; 32
   4394 20                  844 	.db #0x20	; 32
   4395 00                  845 	.db #0x00	; 0
   4396 82                  846 	.db #0x82	; 130
   4397 00                  847 	.db #0x00	; 0
   4398 82                  848 	.db #0x82	; 130
   4399 82                  849 	.db #0x82	; 130
   439A F3                  850 	.db #0xf3	; 243
   439B A2                  851 	.db #0xa2	; 162
   439C                     852 _font_040:
   439C 00                  853 	.db #0x00	; 0
   439D 00                  854 	.db #0x00	; 0
   439E 20                  855 	.db #0x20	; 32
   439F 20                  856 	.db #0x20	; 32
   43A0 20                  857 	.db #0x20	; 32
   43A1 20                  858 	.db #0x20	; 32
   43A2 C3                  859 	.db #0xc3	; 195
   43A3 82                  860 	.db #0x82	; 130
   43A4 82                  861 	.db #0x82	; 130
   43A5 82                  862 	.db #0x82	; 130
   43A6 A2                  863 	.db #0xa2	; 162
   43A7 A2                  864 	.db #0xa2	; 162
   43A8                     865 _font_041:
   43A8 00                  866 	.db #0x00	; 0
   43A9 00                  867 	.db #0x00	; 0
   43AA 30                  868 	.db #0x30	; 48	'0'
   43AB 20                  869 	.db #0x20	; 32
   43AC 10                  870 	.db #0x10	; 16
   43AD 00                  871 	.db #0x00	; 0
   43AE 41                  872 	.db #0x41	; 65	'A'
   43AF 00                  873 	.db #0x00	; 0
   43B0 41                  874 	.db #0x41	; 65	'A'
   43B1 00                  875 	.db #0x00	; 0
   43B2 F3                  876 	.db #0xf3	; 243
   43B3 A2                  877 	.db #0xa2	; 162
   43B4                     878 _font_042:
   43B4 00                  879 	.db #0x00	; 0
   43B5 00                  880 	.db #0x00	; 0
   43B6 30                  881 	.db #0x30	; 48	'0'
   43B7 20                  882 	.db #0x20	; 32
   43B8 10                  883 	.db #0x10	; 16
   43B9 00                  884 	.db #0x00	; 0
   43BA 41                  885 	.db #0x41	; 65	'A'
   43BB 00                  886 	.db #0x00	; 0
   43BC 41                  887 	.db #0x41	; 65	'A'
   43BD 00                  888 	.db #0x00	; 0
   43BE F3                  889 	.db #0xf3	; 243
   43BF 00                  890 	.db #0x00	; 0
   43C0                     891 _font_043:
   43C0 00                  892 	.db #0x00	; 0
   43C1 00                  893 	.db #0x00	; 0
   43C2 20                  894 	.db #0x20	; 32
   43C3 20                  895 	.db #0x20	; 32
   43C4 20                  896 	.db #0x20	; 32
   43C5 20                  897 	.db #0x20	; 32
   43C6 C3                  898 	.db #0xc3	; 195
   43C7 00                  899 	.db #0x00	; 0
   43C8 82                  900 	.db #0x82	; 130
   43C9 82                  901 	.db #0x82	; 130
   43CA A2                  902 	.db #0xa2	; 162
   43CB A2                  903 	.db #0xa2	; 162
   43CC                     904 _font_044:
   43CC 00                  905 	.db #0x00	; 0
   43CD 00                  906 	.db #0x00	; 0
   43CE 20                  907 	.db #0x20	; 32
   43CF 00                  908 	.db #0x00	; 0
   43D0 20                  909 	.db #0x20	; 32
   43D1 00                  910 	.db #0x00	; 0
   43D2 82                  911 	.db #0x82	; 130
   43D3 00                  912 	.db #0x00	; 0
   43D4 82                  913 	.db #0x82	; 130
   43D5 00                  914 	.db #0x00	; 0
   43D6 F3                  915 	.db #0xf3	; 243
   43D7 A2                  916 	.db #0xa2	; 162
   43D8                     917 _font_045:
   43D8 00                  918 	.db #0x00	; 0
   43D9 00                  919 	.db #0x00	; 0
   43DA 20                  920 	.db #0x20	; 32
   43DB 20                  921 	.db #0x20	; 32
   43DC 30                  922 	.db #0x30	; 48	'0'
   43DD 20                  923 	.db #0x20	; 32
   43DE 82                  924 	.db #0x82	; 130
   43DF 82                  925 	.db #0x82	; 130
   43E0 82                  926 	.db #0x82	; 130
   43E1 82                  927 	.db #0x82	; 130
   43E2 A2                  928 	.db #0xa2	; 162
   43E3 A2                  929 	.db #0xa2	; 162
   43E4                     930 _font_046:
   43E4 00                  931 	.db #0x00	; 0
   43E5 00                  932 	.db #0x00	; 0
   43E6 30                  933 	.db #0x30	; 48	'0'
   43E7 20                  934 	.db #0x20	; 32
   43E8 20                  935 	.db #0x20	; 32
   43E9 20                  936 	.db #0x20	; 32
   43EA 82                  937 	.db #0x82	; 130
   43EB 82                  938 	.db #0x82	; 130
   43EC 82                  939 	.db #0x82	; 130
   43ED 82                  940 	.db #0x82	; 130
   43EE A2                  941 	.db #0xa2	; 162
   43EF A2                  942 	.db #0xa2	; 162
   43F0                     943 _font_047:
   43F0 00                  944 	.db #0x00	; 0
   43F1 00                  945 	.db #0x00	; 0
   43F2 30                  946 	.db #0x30	; 48	'0'
   43F3 20                  947 	.db #0x20	; 32
   43F4 20                  948 	.db #0x20	; 32
   43F5 20                  949 	.db #0x20	; 32
   43F6 82                  950 	.db #0x82	; 130
   43F7 82                  951 	.db #0x82	; 130
   43F8 82                  952 	.db #0x82	; 130
   43F9 82                  953 	.db #0x82	; 130
   43FA F3                  954 	.db #0xf3	; 243
   43FB A2                  955 	.db #0xa2	; 162
   43FC                     956 _font_048:
   43FC 00                  957 	.db #0x00	; 0
   43FD 00                  958 	.db #0x00	; 0
   43FE 30                  959 	.db #0x30	; 48	'0'
   43FF 20                  960 	.db #0x20	; 32
   4400 20                  961 	.db #0x20	; 32
   4401 20                  962 	.db #0x20	; 32
   4402 C3                  963 	.db #0xc3	; 195
   4403 82                  964 	.db #0x82	; 130
   4404 82                  965 	.db #0x82	; 130
   4405 00                  966 	.db #0x00	; 0
   4406 A2                  967 	.db #0xa2	; 162
   4407 00                  968 	.db #0x00	; 0
   4408                     969 _font_049:
   4408 00                  970 	.db #0x00	; 0
   4409 00                  971 	.db #0x00	; 0
   440A 30                  972 	.db #0x30	; 48	'0'
   440B 20                  973 	.db #0x20	; 32
   440C 20                  974 	.db #0x20	; 32
   440D 20                  975 	.db #0x20	; 32
   440E 82                  976 	.db #0x82	; 130
   440F 82                  977 	.db #0x82	; 130
   4410 82                  978 	.db #0x82	; 130
   4411 82                  979 	.db #0x82	; 130
   4412 F3                  980 	.db #0xf3	; 243
   4413 00                  981 	.db #0x00	; 0
   4414                     982 _font_050:
   4414 00                  983 	.db #0x00	; 0
   4415 00                  984 	.db #0x00	; 0
   4416 30                  985 	.db #0x30	; 48	'0'
   4417 20                  986 	.db #0x20	; 32
   4418 20                  987 	.db #0x20	; 32
   4419 20                  988 	.db #0x20	; 32
   441A C3                  989 	.db #0xc3	; 195
   441B 00                  990 	.db #0x00	; 0
   441C 82                  991 	.db #0x82	; 130
   441D 82                  992 	.db #0x82	; 130
   441E A2                  993 	.db #0xa2	; 162
   441F A2                  994 	.db #0xa2	; 162
   4420                     995 _font_051:
   4420 00                  996 	.db #0x00	; 0
   4421 00                  997 	.db #0x00	; 0
   4422 10                  998 	.db #0x10	; 16
   4423 20                  999 	.db #0x20	; 32
   4424 20                 1000 	.db #0x20	; 32
   4425 00                 1001 	.db #0x00	; 0
   4426 41                 1002 	.db #0x41	; 65	'A'
   4427 00                 1003 	.db #0x00	; 0
   4428 00                 1004 	.db #0x00	; 0
   4429 82                 1005 	.db #0x82	; 130
   442A F3                 1006 	.db #0xf3	; 243
   442B 00                 1007 	.db #0x00	; 0
   442C                    1008 _font_052:
   442C 00                 1009 	.db #0x00	; 0
   442D 00                 1010 	.db #0x00	; 0
   442E 30                 1011 	.db #0x30	; 48	'0'
   442F 20                 1012 	.db #0x20	; 32
   4430 10                 1013 	.db #0x10	; 16
   4431 00                 1014 	.db #0x00	; 0
   4432 41                 1015 	.db #0x41	; 65	'A'
   4433 00                 1016 	.db #0x00	; 0
   4434 41                 1017 	.db #0x41	; 65	'A'
   4435 00                 1018 	.db #0x00	; 0
   4436 51                 1019 	.db #0x51	; 81	'Q'
   4437 00                 1020 	.db #0x00	; 0
   4438                    1021 _font_053:
   4438 00                 1022 	.db #0x00	; 0
   4439 00                 1023 	.db #0x00	; 0
   443A 20                 1024 	.db #0x20	; 32
   443B 20                 1025 	.db #0x20	; 32
   443C 20                 1026 	.db #0x20	; 32
   443D 20                 1027 	.db #0x20	; 32
   443E 82                 1028 	.db #0x82	; 130
   443F 82                 1029 	.db #0x82	; 130
   4440 82                 1030 	.db #0x82	; 130
   4441 82                 1031 	.db #0x82	; 130
   4442 F3                 1032 	.db #0xf3	; 243
   4443 A2                 1033 	.db #0xa2	; 162
   4444                    1034 _font_054:
   4444 00                 1035 	.db #0x00	; 0
   4445 00                 1036 	.db #0x00	; 0
   4446 20                 1037 	.db #0x20	; 32
   4447 20                 1038 	.db #0x20	; 32
   4448 20                 1039 	.db #0x20	; 32
   4449 20                 1040 	.db #0x20	; 32
   444A 82                 1041 	.db #0x82	; 130
   444B 82                 1042 	.db #0x82	; 130
   444C 41                 1043 	.db #0x41	; 65	'A'
   444D 00                 1044 	.db #0x00	; 0
   444E 51                 1045 	.db #0x51	; 81	'Q'
   444F 00                 1046 	.db #0x00	; 0
   4450                    1047 _font_055:
   4450 00                 1048 	.db #0x00	; 0
   4451 00                 1049 	.db #0x00	; 0
   4452 20                 1050 	.db #0x20	; 32
   4453 20                 1051 	.db #0x20	; 32
   4454 20                 1052 	.db #0x20	; 32
   4455 20                 1053 	.db #0x20	; 32
   4456 82                 1054 	.db #0x82	; 130
   4457 82                 1055 	.db #0x82	; 130
   4458 C3                 1056 	.db #0xc3	; 195
   4459 82                 1057 	.db #0x82	; 130
   445A A2                 1058 	.db #0xa2	; 162
   445B A2                 1059 	.db #0xa2	; 162
   445C                    1060 _font_056:
   445C 00                 1061 	.db #0x00	; 0
   445D 00                 1062 	.db #0x00	; 0
   445E 20                 1063 	.db #0x20	; 32
   445F 20                 1064 	.db #0x20	; 32
   4460 20                 1065 	.db #0x20	; 32
   4461 20                 1066 	.db #0x20	; 32
   4462 41                 1067 	.db #0x41	; 65	'A'
   4463 00                 1068 	.db #0x00	; 0
   4464 82                 1069 	.db #0x82	; 130
   4465 82                 1070 	.db #0x82	; 130
   4466 A2                 1071 	.db #0xa2	; 162
   4467 A2                 1072 	.db #0xa2	; 162
   4468                    1073 _font_057:
   4468 00                 1074 	.db #0x00	; 0
   4469 00                 1075 	.db #0x00	; 0
   446A 20                 1076 	.db #0x20	; 32
   446B 20                 1077 	.db #0x20	; 32
   446C 20                 1078 	.db #0x20	; 32
   446D 20                 1079 	.db #0x20	; 32
   446E C3                 1080 	.db #0xc3	; 195
   446F 82                 1081 	.db #0x82	; 130
   4470 41                 1082 	.db #0x41	; 65	'A'
   4471 00                 1083 	.db #0x00	; 0
   4472 51                 1084 	.db #0x51	; 81	'Q'
   4473 00                 1085 	.db #0x00	; 0
   4474                    1086 _font_058:
   4474 00                 1087 	.db #0x00	; 0
   4475 00                 1088 	.db #0x00	; 0
   4476 30                 1089 	.db #0x30	; 48	'0'
   4477 20                 1090 	.db #0x20	; 32
   4478 00                 1091 	.db #0x00	; 0
   4479 20                 1092 	.db #0x20	; 32
   447A 41                 1093 	.db #0x41	; 65	'A'
   447B 00                 1094 	.db #0x00	; 0
   447C 82                 1095 	.db #0x82	; 130
   447D 00                 1096 	.db #0x00	; 0
   447E F3                 1097 	.db #0xf3	; 243
   447F A2                 1098 	.db #0xa2	; 162
   4480                    1099 _font_059:
   4480 00                 1100 	.db #0x00	; 0
   4481 00                 1101 	.db #0x00	; 0
   4482 10                 1102 	.db #0x10	; 16
   4483 20                 1103 	.db #0x20	; 32
   4484 10                 1104 	.db #0x10	; 16
   4485 00                 1105 	.db #0x00	; 0
   4486 41                 1106 	.db #0x41	; 65	'A'
   4487 00                 1107 	.db #0x00	; 0
   4488 41                 1108 	.db #0x41	; 65	'A'
   4489 00                 1109 	.db #0x00	; 0
   448A 51                 1110 	.db #0x51	; 81	'Q'
   448B A2                 1111 	.db #0xa2	; 162
   448C                    1112 _font_060:
   448C 00                 1113 	.db #0x00	; 0
   448D 00                 1114 	.db #0x00	; 0
   448E 20                 1115 	.db #0x20	; 32
   448F 00                 1116 	.db #0x00	; 0
   4490 20                 1117 	.db #0x20	; 32
   4491 00                 1118 	.db #0x00	; 0
   4492 41                 1119 	.db #0x41	; 65	'A'
   4493 00                 1120 	.db #0x00	; 0
   4494 00                 1121 	.db #0x00	; 0
   4495 82                 1122 	.db #0x82	; 130
   4496 00                 1123 	.db #0x00	; 0
   4497 A2                 1124 	.db #0xa2	; 162
   4498                    1125 _font_061:
   4498 00                 1126 	.db #0x00	; 0
   4499 00                 1127 	.db #0x00	; 0
   449A 10                 1128 	.db #0x10	; 16
   449B 20                 1129 	.db #0x20	; 32
   449C 00                 1130 	.db #0x00	; 0
   449D 20                 1131 	.db #0x20	; 32
   449E 00                 1132 	.db #0x00	; 0
   449F 82                 1133 	.db #0x82	; 130
   44A0 00                 1134 	.db #0x00	; 0
   44A1 82                 1135 	.db #0x82	; 130
   44A2 51                 1136 	.db #0x51	; 81	'Q'
   44A3 A2                 1137 	.db #0xa2	; 162
   44A4                    1138 _font_062:
   44A4 00                 1139 	.db #0x00	; 0
   44A5 00                 1140 	.db #0x00	; 0
   44A6 10                 1141 	.db #0x10	; 16
   44A7 00                 1142 	.db #0x00	; 0
   44A8 20                 1143 	.db #0x20	; 32
   44A9 20                 1144 	.db #0x20	; 32
   44AA 00                 1145 	.db #0x00	; 0
   44AB 00                 1146 	.db #0x00	; 0
   44AC 00                 1147 	.db #0x00	; 0
   44AD 00                 1148 	.db #0x00	; 0
   44AE 00                 1149 	.db #0x00	; 0
   44AF 00                 1150 	.db #0x00	; 0
   44B0                    1151 _font_063:
   44B0 00                 1152 	.db #0x00	; 0
   44B1 00                 1153 	.db #0x00	; 0
   44B2 00                 1154 	.db #0x00	; 0
   44B3 00                 1155 	.db #0x00	; 0
   44B4 00                 1156 	.db #0x00	; 0
   44B5 00                 1157 	.db #0x00	; 0
   44B6 00                 1158 	.db #0x00	; 0
   44B7 00                 1159 	.db #0x00	; 0
   44B8 00                 1160 	.db #0x00	; 0
   44B9 00                 1161 	.db #0x00	; 0
   44BA F3                 1162 	.db #0xf3	; 243
   44BB A2                 1163 	.db #0xa2	; 162
   44BC                    1164 _font_064:
   44BC 00                 1165 	.db #0x00	; 0
   44BD 00                 1166 	.db #0x00	; 0
   44BE 10                 1167 	.db #0x10	; 16
   44BF 00                 1168 	.db #0x00	; 0
   44C0 00                 1169 	.db #0x00	; 0
   44C1 20                 1170 	.db #0x20	; 32
   44C2 00                 1171 	.db #0x00	; 0
   44C3 00                 1172 	.db #0x00	; 0
   44C4 00                 1173 	.db #0x00	; 0
   44C5 00                 1174 	.db #0x00	; 0
   44C6 00                 1175 	.db #0x00	; 0
   44C7 00                 1176 	.db #0x00	; 0
   44C8                    1177 _font_065:
   44C8 00                 1178 	.db #0x00	; 0
   44C9 00                 1179 	.db #0x00	; 0
   44CA 30                 1180 	.db #0x30	; 48	'0'
   44CB 20                 1181 	.db #0x20	; 32
   44CC 20                 1182 	.db #0x20	; 32
   44CD 20                 1183 	.db #0x20	; 32
   44CE C3                 1184 	.db #0xc3	; 195
   44CF 82                 1185 	.db #0x82	; 130
   44D0 82                 1186 	.db #0x82	; 130
   44D1 82                 1187 	.db #0x82	; 130
   44D2 A2                 1188 	.db #0xa2	; 162
   44D3 A2                 1189 	.db #0xa2	; 162
   44D4                    1190 _font_066:
   44D4 00                 1191 	.db #0x00	; 0
   44D5 00                 1192 	.db #0x00	; 0
   44D6 30                 1193 	.db #0x30	; 48	'0'
   44D7 00                 1194 	.db #0x00	; 0
   44D8 20                 1195 	.db #0x20	; 32
   44D9 20                 1196 	.db #0x20	; 32
   44DA C3                 1197 	.db #0xc3	; 195
   44DB 00                 1198 	.db #0x00	; 0
   44DC 82                 1199 	.db #0x82	; 130
   44DD 82                 1200 	.db #0x82	; 130
   44DE F3                 1201 	.db #0xf3	; 243
   44DF 00                 1202 	.db #0x00	; 0
   44E0                    1203 _font_067:
   44E0 00                 1204 	.db #0x00	; 0
   44E1 00                 1205 	.db #0x00	; 0
   44E2 30                 1206 	.db #0x30	; 48	'0'
   44E3 20                 1207 	.db #0x20	; 32
   44E4 20                 1208 	.db #0x20	; 32
   44E5 00                 1209 	.db #0x00	; 0
   44E6 82                 1210 	.db #0x82	; 130
   44E7 00                 1211 	.db #0x00	; 0
   44E8 82                 1212 	.db #0x82	; 130
   44E9 00                 1213 	.db #0x00	; 0
   44EA F3                 1214 	.db #0xf3	; 243
   44EB A2                 1215 	.db #0xa2	; 162
   44EC                    1216 _font_068:
   44EC 00                 1217 	.db #0x00	; 0
   44ED 00                 1218 	.db #0x00	; 0
   44EE 30                 1219 	.db #0x30	; 48	'0'
   44EF 00                 1220 	.db #0x00	; 0
   44F0 20                 1221 	.db #0x20	; 32
   44F1 20                 1222 	.db #0x20	; 32
   44F2 82                 1223 	.db #0x82	; 130
   44F3 82                 1224 	.db #0x82	; 130
   44F4 82                 1225 	.db #0x82	; 130
   44F5 82                 1226 	.db #0x82	; 130
   44F6 F3                 1227 	.db #0xf3	; 243
   44F7 00                 1228 	.db #0x00	; 0
   44F8                    1229 _font_069:
   44F8 00                 1230 	.db #0x00	; 0
   44F9 00                 1231 	.db #0x00	; 0
   44FA 30                 1232 	.db #0x30	; 48	'0'
   44FB 20                 1233 	.db #0x20	; 32
   44FC 20                 1234 	.db #0x20	; 32
   44FD 00                 1235 	.db #0x00	; 0
   44FE C3                 1236 	.db #0xc3	; 195
   44FF 00                 1237 	.db #0x00	; 0
   4500 82                 1238 	.db #0x82	; 130
   4501 00                 1239 	.db #0x00	; 0
   4502 F3                 1240 	.db #0xf3	; 243
   4503 A2                 1241 	.db #0xa2	; 162
   4504                    1242 _font_070:
   4504 00                 1243 	.db #0x00	; 0
   4505 00                 1244 	.db #0x00	; 0
   4506 30                 1245 	.db #0x30	; 48	'0'
   4507 20                 1246 	.db #0x20	; 32
   4508 20                 1247 	.db #0x20	; 32
   4509 00                 1248 	.db #0x00	; 0
   450A C3                 1249 	.db #0xc3	; 195
   450B 00                 1250 	.db #0x00	; 0
   450C 82                 1251 	.db #0x82	; 130
   450D 00                 1252 	.db #0x00	; 0
   450E A2                 1253 	.db #0xa2	; 162
   450F 00                 1254 	.db #0x00	; 0
   4510                    1255 _font_071:
   4510 00                 1256 	.db #0x00	; 0
   4511 00                 1257 	.db #0x00	; 0
   4512 30                 1258 	.db #0x30	; 48	'0'
   4513 20                 1259 	.db #0x20	; 32
   4514 20                 1260 	.db #0x20	; 32
   4515 00                 1261 	.db #0x00	; 0
   4516 82                 1262 	.db #0x82	; 130
   4517 00                 1263 	.db #0x00	; 0
   4518 82                 1264 	.db #0x82	; 130
   4519 82                 1265 	.db #0x82	; 130
   451A F3                 1266 	.db #0xf3	; 243
   451B A2                 1267 	.db #0xa2	; 162
   451C                    1268 _font_072:
   451C 00                 1269 	.db #0x00	; 0
   451D 00                 1270 	.db #0x00	; 0
   451E 20                 1271 	.db #0x20	; 32
   451F 20                 1272 	.db #0x20	; 32
   4520 20                 1273 	.db #0x20	; 32
   4521 20                 1274 	.db #0x20	; 32
   4522 C3                 1275 	.db #0xc3	; 195
   4523 82                 1276 	.db #0x82	; 130
   4524 82                 1277 	.db #0x82	; 130
   4525 82                 1278 	.db #0x82	; 130
   4526 A2                 1279 	.db #0xa2	; 162
   4527 A2                 1280 	.db #0xa2	; 162
   4528                    1281 _font_073:
   4528 00                 1282 	.db #0x00	; 0
   4529 00                 1283 	.db #0x00	; 0
   452A 30                 1284 	.db #0x30	; 48	'0'
   452B 20                 1285 	.db #0x20	; 32
   452C 10                 1286 	.db #0x10	; 16
   452D 00                 1287 	.db #0x00	; 0
   452E 41                 1288 	.db #0x41	; 65	'A'
   452F 00                 1289 	.db #0x00	; 0
   4530 41                 1290 	.db #0x41	; 65	'A'
   4531 00                 1291 	.db #0x00	; 0
   4532 F3                 1292 	.db #0xf3	; 243
   4533 A2                 1293 	.db #0xa2	; 162
   4534                    1294 _font_074:
   4534 00                 1295 	.db #0x00	; 0
   4535 00                 1296 	.db #0x00	; 0
   4536 30                 1297 	.db #0x30	; 48	'0'
   4537 20                 1298 	.db #0x20	; 32
   4538 10                 1299 	.db #0x10	; 16
   4539 00                 1300 	.db #0x00	; 0
   453A 41                 1301 	.db #0x41	; 65	'A'
   453B 00                 1302 	.db #0x00	; 0
   453C 41                 1303 	.db #0x41	; 65	'A'
   453D 00                 1304 	.db #0x00	; 0
   453E F3                 1305 	.db #0xf3	; 243
   453F 00                 1306 	.db #0x00	; 0
   4540                    1307 _font_075:
   4540 00                 1308 	.db #0x00	; 0
   4541 00                 1309 	.db #0x00	; 0
   4542 20                 1310 	.db #0x20	; 32
   4543 20                 1311 	.db #0x20	; 32
   4544 20                 1312 	.db #0x20	; 32
   4545 20                 1313 	.db #0x20	; 32
   4546 C3                 1314 	.db #0xc3	; 195
   4547 00                 1315 	.db #0x00	; 0
   4548 82                 1316 	.db #0x82	; 130
   4549 82                 1317 	.db #0x82	; 130
   454A A2                 1318 	.db #0xa2	; 162
   454B A2                 1319 	.db #0xa2	; 162
   454C                    1320 _font_076:
   454C 00                 1321 	.db #0x00	; 0
   454D 00                 1322 	.db #0x00	; 0
   454E 20                 1323 	.db #0x20	; 32
   454F 00                 1324 	.db #0x00	; 0
   4550 20                 1325 	.db #0x20	; 32
   4551 00                 1326 	.db #0x00	; 0
   4552 82                 1327 	.db #0x82	; 130
   4553 00                 1328 	.db #0x00	; 0
   4554 82                 1329 	.db #0x82	; 130
   4555 00                 1330 	.db #0x00	; 0
   4556 F3                 1331 	.db #0xf3	; 243
   4557 A2                 1332 	.db #0xa2	; 162
   4558                    1333 _font_077:
   4558 00                 1334 	.db #0x00	; 0
   4559 00                 1335 	.db #0x00	; 0
   455A 20                 1336 	.db #0x20	; 32
   455B 20                 1337 	.db #0x20	; 32
   455C 30                 1338 	.db #0x30	; 48	'0'
   455D 20                 1339 	.db #0x20	; 32
   455E 82                 1340 	.db #0x82	; 130
   455F 82                 1341 	.db #0x82	; 130
   4560 82                 1342 	.db #0x82	; 130
   4561 82                 1343 	.db #0x82	; 130
   4562 A2                 1344 	.db #0xa2	; 162
   4563 A2                 1345 	.db #0xa2	; 162
   4564                    1346 _font_078:
   4564 00                 1347 	.db #0x00	; 0
   4565 00                 1348 	.db #0x00	; 0
   4566 30                 1349 	.db #0x30	; 48	'0'
   4567 20                 1350 	.db #0x20	; 32
   4568 20                 1351 	.db #0x20	; 32
   4569 20                 1352 	.db #0x20	; 32
   456A 82                 1353 	.db #0x82	; 130
   456B 82                 1354 	.db #0x82	; 130
   456C 82                 1355 	.db #0x82	; 130
   456D 82                 1356 	.db #0x82	; 130
   456E A2                 1357 	.db #0xa2	; 162
   456F A2                 1358 	.db #0xa2	; 162
   4570                    1359 _font_079:
   4570 00                 1360 	.db #0x00	; 0
   4571 00                 1361 	.db #0x00	; 0
   4572 30                 1362 	.db #0x30	; 48	'0'
   4573 20                 1363 	.db #0x20	; 32
   4574 20                 1364 	.db #0x20	; 32
   4575 20                 1365 	.db #0x20	; 32
   4576 82                 1366 	.db #0x82	; 130
   4577 82                 1367 	.db #0x82	; 130
   4578 82                 1368 	.db #0x82	; 130
   4579 82                 1369 	.db #0x82	; 130
   457A F3                 1370 	.db #0xf3	; 243
   457B A2                 1371 	.db #0xa2	; 162
   457C                    1372 _font_080:
   457C 00                 1373 	.db #0x00	; 0
   457D 00                 1374 	.db #0x00	; 0
   457E 30                 1375 	.db #0x30	; 48	'0'
   457F 20                 1376 	.db #0x20	; 32
   4580 20                 1377 	.db #0x20	; 32
   4581 20                 1378 	.db #0x20	; 32
   4582 C3                 1379 	.db #0xc3	; 195
   4583 82                 1380 	.db #0x82	; 130
   4584 82                 1381 	.db #0x82	; 130
   4585 00                 1382 	.db #0x00	; 0
   4586 A2                 1383 	.db #0xa2	; 162
   4587 00                 1384 	.db #0x00	; 0
   4588                    1385 _font_081:
   4588 00                 1386 	.db #0x00	; 0
   4589 00                 1387 	.db #0x00	; 0
   458A 30                 1388 	.db #0x30	; 48	'0'
   458B 20                 1389 	.db #0x20	; 32
   458C 20                 1390 	.db #0x20	; 32
   458D 20                 1391 	.db #0x20	; 32
   458E 82                 1392 	.db #0x82	; 130
   458F 82                 1393 	.db #0x82	; 130
   4590 82                 1394 	.db #0x82	; 130
   4591 82                 1395 	.db #0x82	; 130
   4592 F3                 1396 	.db #0xf3	; 243
   4593 00                 1397 	.db #0x00	; 0
   4594                    1398 _font_082:
   4594 00                 1399 	.db #0x00	; 0
   4595 00                 1400 	.db #0x00	; 0
   4596 30                 1401 	.db #0x30	; 48	'0'
   4597 20                 1402 	.db #0x20	; 32
   4598 20                 1403 	.db #0x20	; 32
   4599 20                 1404 	.db #0x20	; 32
   459A C3                 1405 	.db #0xc3	; 195
   459B 00                 1406 	.db #0x00	; 0
   459C 82                 1407 	.db #0x82	; 130
   459D 82                 1408 	.db #0x82	; 130
   459E A2                 1409 	.db #0xa2	; 162
   459F A2                 1410 	.db #0xa2	; 162
   45A0                    1411 _font_083:
   45A0 00                 1412 	.db #0x00	; 0
   45A1 00                 1413 	.db #0x00	; 0
   45A2 10                 1414 	.db #0x10	; 16
   45A3 20                 1415 	.db #0x20	; 32
   45A4 20                 1416 	.db #0x20	; 32
   45A5 00                 1417 	.db #0x00	; 0
   45A6 41                 1418 	.db #0x41	; 65	'A'
   45A7 00                 1419 	.db #0x00	; 0
   45A8 00                 1420 	.db #0x00	; 0
   45A9 82                 1421 	.db #0x82	; 130
   45AA F3                 1422 	.db #0xf3	; 243
   45AB 00                 1423 	.db #0x00	; 0
   45AC                    1424 _font_084:
   45AC 00                 1425 	.db #0x00	; 0
   45AD 00                 1426 	.db #0x00	; 0
   45AE 30                 1427 	.db #0x30	; 48	'0'
   45AF 20                 1428 	.db #0x20	; 32
   45B0 10                 1429 	.db #0x10	; 16
   45B1 00                 1430 	.db #0x00	; 0
   45B2 41                 1431 	.db #0x41	; 65	'A'
   45B3 00                 1432 	.db #0x00	; 0
   45B4 41                 1433 	.db #0x41	; 65	'A'
   45B5 00                 1434 	.db #0x00	; 0
   45B6 51                 1435 	.db #0x51	; 81	'Q'
   45B7 00                 1436 	.db #0x00	; 0
   45B8                    1437 _font_085:
   45B8 00                 1438 	.db #0x00	; 0
   45B9 00                 1439 	.db #0x00	; 0
   45BA 20                 1440 	.db #0x20	; 32
   45BB 20                 1441 	.db #0x20	; 32
   45BC 20                 1442 	.db #0x20	; 32
   45BD 20                 1443 	.db #0x20	; 32
   45BE 82                 1444 	.db #0x82	; 130
   45BF 82                 1445 	.db #0x82	; 130
   45C0 82                 1446 	.db #0x82	; 130
   45C1 82                 1447 	.db #0x82	; 130
   45C2 F3                 1448 	.db #0xf3	; 243
   45C3 A2                 1449 	.db #0xa2	; 162
   45C4                    1450 _font_086:
   45C4 00                 1451 	.db #0x00	; 0
   45C5 00                 1452 	.db #0x00	; 0
   45C6 20                 1453 	.db #0x20	; 32
   45C7 20                 1454 	.db #0x20	; 32
   45C8 20                 1455 	.db #0x20	; 32
   45C9 20                 1456 	.db #0x20	; 32
   45CA 82                 1457 	.db #0x82	; 130
   45CB 82                 1458 	.db #0x82	; 130
   45CC 41                 1459 	.db #0x41	; 65	'A'
   45CD 00                 1460 	.db #0x00	; 0
   45CE 51                 1461 	.db #0x51	; 81	'Q'
   45CF 00                 1462 	.db #0x00	; 0
   45D0                    1463 _font_087:
   45D0 00                 1464 	.db #0x00	; 0
   45D1 00                 1465 	.db #0x00	; 0
   45D2 20                 1466 	.db #0x20	; 32
   45D3 20                 1467 	.db #0x20	; 32
   45D4 20                 1468 	.db #0x20	; 32
   45D5 20                 1469 	.db #0x20	; 32
   45D6 82                 1470 	.db #0x82	; 130
   45D7 82                 1471 	.db #0x82	; 130
   45D8 C3                 1472 	.db #0xc3	; 195
   45D9 82                 1473 	.db #0x82	; 130
   45DA A2                 1474 	.db #0xa2	; 162
   45DB A2                 1475 	.db #0xa2	; 162
   45DC                    1476 _font_088:
   45DC 00                 1477 	.db #0x00	; 0
   45DD 00                 1478 	.db #0x00	; 0
   45DE 20                 1479 	.db #0x20	; 32
   45DF 20                 1480 	.db #0x20	; 32
   45E0 20                 1481 	.db #0x20	; 32
   45E1 20                 1482 	.db #0x20	; 32
   45E2 41                 1483 	.db #0x41	; 65	'A'
   45E3 00                 1484 	.db #0x00	; 0
   45E4 82                 1485 	.db #0x82	; 130
   45E5 82                 1486 	.db #0x82	; 130
   45E6 A2                 1487 	.db #0xa2	; 162
   45E7 A2                 1488 	.db #0xa2	; 162
   45E8                    1489 _font_089:
   45E8 00                 1490 	.db #0x00	; 0
   45E9 00                 1491 	.db #0x00	; 0
   45EA 20                 1492 	.db #0x20	; 32
   45EB 20                 1493 	.db #0x20	; 32
   45EC 20                 1494 	.db #0x20	; 32
   45ED 20                 1495 	.db #0x20	; 32
   45EE C3                 1496 	.db #0xc3	; 195
   45EF 82                 1497 	.db #0x82	; 130
   45F0 41                 1498 	.db #0x41	; 65	'A'
   45F1 00                 1499 	.db #0x00	; 0
   45F2 51                 1500 	.db #0x51	; 81	'Q'
   45F3 00                 1501 	.db #0x00	; 0
   45F4                    1502 _font_090:
   45F4 00                 1503 	.db #0x00	; 0
   45F5 00                 1504 	.db #0x00	; 0
   45F6 30                 1505 	.db #0x30	; 48	'0'
   45F7 20                 1506 	.db #0x20	; 32
   45F8 00                 1507 	.db #0x00	; 0
   45F9 20                 1508 	.db #0x20	; 32
   45FA 41                 1509 	.db #0x41	; 65	'A'
   45FB 00                 1510 	.db #0x00	; 0
   45FC 82                 1511 	.db #0x82	; 130
   45FD 00                 1512 	.db #0x00	; 0
   45FE F3                 1513 	.db #0xf3	; 243
   45FF A2                 1514 	.db #0xa2	; 162
   4600                    1515 _font_091:
   4600 00                 1516 	.db #0x00	; 0
   4601 00                 1517 	.db #0x00	; 0
   4602 00                 1518 	.db #0x00	; 0
   4603 20                 1519 	.db #0x20	; 32
   4604 10                 1520 	.db #0x10	; 16
   4605 00                 1521 	.db #0x00	; 0
   4606 41                 1522 	.db #0x41	; 65	'A'
   4607 00                 1523 	.db #0x00	; 0
   4608 41                 1524 	.db #0x41	; 65	'A'
   4609 00                 1525 	.db #0x00	; 0
   460A 00                 1526 	.db #0x00	; 0
   460B A2                 1527 	.db #0xa2	; 162
   460C                    1528 _font_092:
   460C 00                 1529 	.db #0x00	; 0
   460D 00                 1530 	.db #0x00	; 0
   460E 10                 1531 	.db #0x10	; 16
   460F 00                 1532 	.db #0x00	; 0
   4610 10                 1533 	.db #0x10	; 16
   4611 00                 1534 	.db #0x00	; 0
   4612 41                 1535 	.db #0x41	; 65	'A'
   4613 00                 1536 	.db #0x00	; 0
   4614 41                 1537 	.db #0x41	; 65	'A'
   4615 00                 1538 	.db #0x00	; 0
   4616 51                 1539 	.db #0x51	; 81	'Q'
   4617 00                 1540 	.db #0x00	; 0
   4618                    1541 _font_093:
   4618 00                 1542 	.db #0x00	; 0
   4619 00                 1543 	.db #0x00	; 0
   461A 10                 1544 	.db #0x10	; 16
   461B 00                 1545 	.db #0x00	; 0
   461C 00                 1546 	.db #0x00	; 0
   461D 20                 1547 	.db #0x20	; 32
   461E 00                 1548 	.db #0x00	; 0
   461F 82                 1549 	.db #0x82	; 130
   4620 00                 1550 	.db #0x00	; 0
   4621 82                 1551 	.db #0x82	; 130
   4622 51                 1552 	.db #0x51	; 81	'Q'
   4623 00                 1553 	.db #0x00	; 0
   4624                    1554 _font_094:
   4624 00                 1555 	.db #0x00	; 0
   4625 00                 1556 	.db #0x00	; 0
   4626 10                 1557 	.db #0x10	; 16
   4627 20                 1558 	.db #0x20	; 32
   4628 20                 1559 	.db #0x20	; 32
   4629 20                 1560 	.db #0x20	; 32
   462A 00                 1561 	.db #0x00	; 0
   462B 00                 1562 	.db #0x00	; 0
   462C 00                 1563 	.db #0x00	; 0
   462D 00                 1564 	.db #0x00	; 0
   462E 00                 1565 	.db #0x00	; 0
   462F 00                 1566 	.db #0x00	; 0
   4630                    1567 _font_095:
   4630 AA                 1568 	.db #0xaa	; 170
   4631 00                 1569 	.db #0x00	; 0
   4632 00                 1570 	.db #0x00	; 0
   4633 00                 1571 	.db #0x00	; 0
   4634 00                 1572 	.db #0x00	; 0
   4635 00                 1573 	.db #0x00	; 0
   4636 00                 1574 	.db #0x00	; 0
   4637 00                 1575 	.db #0x00	; 0
   4638 00                 1576 	.db #0x00	; 0
   4639 00                 1577 	.db #0x00	; 0
   463A 00                 1578 	.db #0x00	; 0
   463B 00                 1579 	.db #0x00	; 0
   463C                    1580 _font_096:
   463C 00                 1581 	.db #0x00	; 0
   463D 00                 1582 	.db #0x00	; 0
   463E 00                 1583 	.db #0x00	; 0
   463F 00                 1584 	.db #0x00	; 0
   4640 00                 1585 	.db #0x00	; 0
   4641 00                 1586 	.db #0x00	; 0
   4642 00                 1587 	.db #0x00	; 0
   4643 00                 1588 	.db #0x00	; 0
   4644 00                 1589 	.db #0x00	; 0
   4645 00                 1590 	.db #0x00	; 0
   4646 00                 1591 	.db #0x00	; 0
   4647 00                 1592 	.db #0x00	; 0
   4648                    1593 _font_097:
   4648 00                 1594 	.db #0x00	; 0
   4649 00                 1595 	.db #0x00	; 0
   464A 40                 1596 	.db #0x40	; 64
   464B 00                 1597 	.db #0x00	; 0
   464C 40                 1598 	.db #0x40	; 64
   464D 00                 1599 	.db #0x00	; 0
   464E 01                 1600 	.db #0x01	; 1
   464F 00                 1601 	.db #0x00	; 0
   4650 00                 1602 	.db #0x00	; 0
   4651 00                 1603 	.db #0x00	; 0
   4652 11                 1604 	.db #0x11	; 17
   4653 00                 1605 	.db #0x00	; 0
   4654                    1606 _font_098:
   4654 00                 1607 	.db #0x00	; 0
   4655 00                 1608 	.db #0x00	; 0
   4656 80                 1609 	.db #0x80	; 128
   4657 80                 1610 	.db #0x80	; 128
   4658 00                 1611 	.db #0x00	; 0
   4659 00                 1612 	.db #0x00	; 0
   465A 00                 1613 	.db #0x00	; 0
   465B 00                 1614 	.db #0x00	; 0
   465C 00                 1615 	.db #0x00	; 0
   465D 00                 1616 	.db #0x00	; 0
   465E 00                 1617 	.db #0x00	; 0
   465F 00                 1618 	.db #0x00	; 0
   4660                    1619 _font_099:
   4660 00                 1620 	.db #0x00	; 0
   4661 00                 1621 	.db #0x00	; 0
   4662 80                 1622 	.db #0x80	; 128
   4663 80                 1623 	.db #0x80	; 128
   4664 C0                 1624 	.db #0xc0	; 192
   4665 80                 1625 	.db #0x80	; 128
   4666 02                 1626 	.db #0x02	; 2
   4667 02                 1627 	.db #0x02	; 2
   4668 03                 1628 	.db #0x03	; 3
   4669 02                 1629 	.db #0x02	; 2
   466A 22                 1630 	.db #0x22	; 34
   466B 22                 1631 	.db #0x22	; 34
   466C                    1632 _font_100:
   466C 00                 1633 	.db #0x00	; 0
   466D 00                 1634 	.db #0x00	; 0
   466E 40                 1635 	.db #0x40	; 64
   466F 80                 1636 	.db #0x80	; 128
   4670 C0                 1637 	.db #0xc0	; 192
   4671 00                 1638 	.db #0x00	; 0
   4672 01                 1639 	.db #0x01	; 1
   4673 02                 1640 	.db #0x02	; 2
   4674 03                 1641 	.db #0x03	; 3
   4675 00                 1642 	.db #0x00	; 0
   4676 11                 1643 	.db #0x11	; 17
   4677 00                 1644 	.db #0x00	; 0
   4678                    1645 _font_101:
   4678 00                 1646 	.db #0x00	; 0
   4679 00                 1647 	.db #0x00	; 0
   467A 80                 1648 	.db #0x80	; 128
   467B 80                 1649 	.db #0x80	; 128
   467C 00                 1650 	.db #0x00	; 0
   467D 80                 1651 	.db #0x80	; 128
   467E 01                 1652 	.db #0x01	; 1
   467F 00                 1653 	.db #0x00	; 0
   4680 02                 1654 	.db #0x02	; 2
   4681 00                 1655 	.db #0x00	; 0
   4682 22                 1656 	.db #0x22	; 34
   4683 22                 1657 	.db #0x22	; 34
   4684                    1658 _font_102:
   4684 00                 1659 	.db #0x00	; 0
   4685 00                 1660 	.db #0x00	; 0
   4686 00                 1661 	.db #0x00	; 0
   4687 80                 1662 	.db #0x80	; 128
   4688 40                 1663 	.db #0x40	; 64
   4689 40                 1664 	.db #0x40	; 64
   468A 00                 1665 	.db #0x00	; 0
   468B 02                 1666 	.db #0x02	; 2
   468C 01                 1667 	.db #0x01	; 1
   468D 01                 1668 	.db #0x01	; 1
   468E 00                 1669 	.db #0x00	; 0
   468F 33                 1670 	.db #0x33	; 51	'3'
   4690                    1671 _font_103:
   4690 00                 1672 	.db #0x00	; 0
   4691 00                 1673 	.db #0x00	; 0
   4692 00                 1674 	.db #0x00	; 0
   4693 80                 1675 	.db #0x80	; 128
   4694 40                 1676 	.db #0x40	; 64
   4695 00                 1677 	.db #0x00	; 0
   4696 00                 1678 	.db #0x00	; 0
   4697 00                 1679 	.db #0x00	; 0
   4698 00                 1680 	.db #0x00	; 0
   4699 00                 1681 	.db #0x00	; 0
   469A 00                 1682 	.db #0x00	; 0
   469B 00                 1683 	.db #0x00	; 0
   469C                    1684 _font_104:
   469C 00                 1685 	.db #0x00	; 0
   469D 00                 1686 	.db #0x00	; 0
   469E 00                 1687 	.db #0x00	; 0
   469F 80                 1688 	.db #0x80	; 128
   46A0 40                 1689 	.db #0x40	; 64
   46A1 00                 1690 	.db #0x00	; 0
   46A2 01                 1691 	.db #0x01	; 1
   46A3 00                 1692 	.db #0x00	; 0
   46A4 01                 1693 	.db #0x01	; 1
   46A5 00                 1694 	.db #0x00	; 0
   46A6 00                 1695 	.db #0x00	; 0
   46A7 22                 1696 	.db #0x22	; 34
   46A8                    1697 _font_105:
   46A8 00                 1698 	.db #0x00	; 0
   46A9 00                 1699 	.db #0x00	; 0
   46AA 40                 1700 	.db #0x40	; 64
   46AB 00                 1701 	.db #0x00	; 0
   46AC 00                 1702 	.db #0x00	; 0
   46AD 80                 1703 	.db #0x80	; 128
   46AE 00                 1704 	.db #0x00	; 0
   46AF 02                 1705 	.db #0x02	; 2
   46B0 00                 1706 	.db #0x00	; 0
   46B1 02                 1707 	.db #0x02	; 2
   46B2 11                 1708 	.db #0x11	; 17
   46B3 00                 1709 	.db #0x00	; 0
   46B4                    1710 _font_106:
   46B4 00                 1711 	.db #0x00	; 0
   46B5 00                 1712 	.db #0x00	; 0
   46B6 80                 1713 	.db #0x80	; 128
   46B7 80                 1714 	.db #0x80	; 128
   46B8 40                 1715 	.db #0x40	; 64
   46B9 00                 1716 	.db #0x00	; 0
   46BA 03                 1717 	.db #0x03	; 3
   46BB 02                 1718 	.db #0x02	; 2
   46BC 01                 1719 	.db #0x01	; 1
   46BD 00                 1720 	.db #0x00	; 0
   46BE 22                 1721 	.db #0x22	; 34
   46BF 22                 1722 	.db #0x22	; 34
   46C0                    1723 _font_107:
   46C0 00                 1724 	.db #0x00	; 0
   46C1 00                 1725 	.db #0x00	; 0
   46C2 00                 1726 	.db #0x00	; 0
   46C3 00                 1727 	.db #0x00	; 0
   46C4 40                 1728 	.db #0x40	; 64
   46C5 00                 1729 	.db #0x00	; 0
   46C6 03                 1730 	.db #0x03	; 3
   46C7 02                 1731 	.db #0x02	; 2
   46C8 01                 1732 	.db #0x01	; 1
   46C9 00                 1733 	.db #0x00	; 0
   46CA 00                 1734 	.db #0x00	; 0
   46CB 00                 1735 	.db #0x00	; 0
   46CC                    1736 _font_108:
   46CC 00                 1737 	.db #0x00	; 0
   46CD 00                 1738 	.db #0x00	; 0
   46CE 00                 1739 	.db #0x00	; 0
   46CF 00                 1740 	.db #0x00	; 0
   46D0 00                 1741 	.db #0x00	; 0
   46D1 00                 1742 	.db #0x00	; 0
   46D2 00                 1743 	.db #0x00	; 0
   46D3 00                 1744 	.db #0x00	; 0
   46D4 01                 1745 	.db #0x01	; 1
   46D5 00                 1746 	.db #0x00	; 0
   46D6 22                 1747 	.db #0x22	; 34
   46D7 00                 1748 	.db #0x00	; 0
   46D8                    1749 _font_109:
   46D8 00                 1750 	.db #0x00	; 0
   46D9 00                 1751 	.db #0x00	; 0
   46DA 00                 1752 	.db #0x00	; 0
   46DB 00                 1753 	.db #0x00	; 0
   46DC 00                 1754 	.db #0x00	; 0
   46DD 00                 1755 	.db #0x00	; 0
   46DE 03                 1756 	.db #0x03	; 3
   46DF 02                 1757 	.db #0x02	; 2
   46E0 00                 1758 	.db #0x00	; 0
   46E1 00                 1759 	.db #0x00	; 0
   46E2 00                 1760 	.db #0x00	; 0
   46E3 00                 1761 	.db #0x00	; 0
   46E4                    1762 _font_110:
   46E4 00                 1763 	.db #0x00	; 0
   46E5 00                 1764 	.db #0x00	; 0
   46E6 00                 1765 	.db #0x00	; 0
   46E7 00                 1766 	.db #0x00	; 0
   46E8 00                 1767 	.db #0x00	; 0
   46E9 00                 1768 	.db #0x00	; 0
   46EA 00                 1769 	.db #0x00	; 0
   46EB 00                 1770 	.db #0x00	; 0
   46EC 00                 1771 	.db #0x00	; 0
   46ED 00                 1772 	.db #0x00	; 0
   46EE 11                 1773 	.db #0x11	; 17
   46EF 00                 1774 	.db #0x00	; 0
   46F0                    1775 _font_111:
   46F0 00                 1776 	.db #0x00	; 0
   46F1 00                 1777 	.db #0x00	; 0
   46F2 00                 1778 	.db #0x00	; 0
   46F3 80                 1779 	.db #0x80	; 128
   46F4 00                 1780 	.db #0x00	; 0
   46F5 80                 1781 	.db #0x80	; 128
   46F6 01                 1782 	.db #0x01	; 1
   46F7 00                 1783 	.db #0x00	; 0
   46F8 02                 1784 	.db #0x02	; 2
   46F9 00                 1785 	.db #0x00	; 0
   46FA 22                 1786 	.db #0x22	; 34
   46FB 00                 1787 	.db #0x00	; 0
   46FC                    1788 _font_112:
   46FC 00                 1789 	.db #0x00	; 0
   46FD 00                 1790 	.db #0x00	; 0
   46FE C0                 1791 	.db #0xc0	; 192
   46FF 80                 1792 	.db #0x80	; 128
   4700 80                 1793 	.db #0x80	; 128
   4701 80                 1794 	.db #0x80	; 128
   4702 02                 1795 	.db #0x02	; 2
   4703 02                 1796 	.db #0x02	; 2
   4704 02                 1797 	.db #0x02	; 2
   4705 02                 1798 	.db #0x02	; 2
   4706 33                 1799 	.db #0x33	; 51	'3'
   4707 22                 1800 	.db #0x22	; 34
   4708                    1801 _font_113:
   4708 00                 1802 	.db #0x00	; 0
   4709 00                 1803 	.db #0x00	; 0
   470A 40                 1804 	.db #0x40	; 64
   470B 00                 1805 	.db #0x00	; 0
   470C 40                 1806 	.db #0x40	; 64
   470D 00                 1807 	.db #0x00	; 0
   470E 01                 1808 	.db #0x01	; 1
   470F 00                 1809 	.db #0x00	; 0
   4710 01                 1810 	.db #0x01	; 1
   4711 00                 1811 	.db #0x00	; 0
   4712 11                 1812 	.db #0x11	; 17
   4713 00                 1813 	.db #0x00	; 0
   4714                    1814 _font_114:
   4714 00                 1815 	.db #0x00	; 0
   4715 00                 1816 	.db #0x00	; 0
   4716 C0                 1817 	.db #0xc0	; 192
   4717 80                 1818 	.db #0x80	; 128
   4718 00                 1819 	.db #0x00	; 0
   4719 80                 1820 	.db #0x80	; 128
   471A 03                 1821 	.db #0x03	; 3
   471B 02                 1822 	.db #0x02	; 2
   471C 02                 1823 	.db #0x02	; 2
   471D 00                 1824 	.db #0x00	; 0
   471E 33                 1825 	.db #0x33	; 51	'3'
   471F 22                 1826 	.db #0x22	; 34
   4720                    1827 _font_115:
   4720 00                 1828 	.db #0x00	; 0
   4721 00                 1829 	.db #0x00	; 0
   4722 C0                 1830 	.db #0xc0	; 192
   4723 80                 1831 	.db #0x80	; 128
   4724 00                 1832 	.db #0x00	; 0
   4725 80                 1833 	.db #0x80	; 128
   4726 01                 1834 	.db #0x01	; 1
   4727 02                 1835 	.db #0x02	; 2
   4728 00                 1836 	.db #0x00	; 0
   4729 02                 1837 	.db #0x02	; 2
   472A 33                 1838 	.db #0x33	; 51	'3'
   472B 22                 1839 	.db #0x22	; 34
   472C                    1840 _font_116:
   472C 00                 1841 	.db #0x00	; 0
   472D 00                 1842 	.db #0x00	; 0
   472E 80                 1843 	.db #0x80	; 128
   472F 80                 1844 	.db #0x80	; 128
   4730 80                 1845 	.db #0x80	; 128
   4731 80                 1846 	.db #0x80	; 128
   4732 03                 1847 	.db #0x03	; 3
   4733 02                 1848 	.db #0x02	; 2
   4734 00                 1849 	.db #0x00	; 0
   4735 02                 1850 	.db #0x02	; 2
   4736 00                 1851 	.db #0x00	; 0
   4737 22                 1852 	.db #0x22	; 34
   4738                    1853 _font_117:
   4738 00                 1854 	.db #0x00	; 0
   4739 00                 1855 	.db #0x00	; 0
   473A C0                 1856 	.db #0xc0	; 192
   473B 80                 1857 	.db #0x80	; 128
   473C 80                 1858 	.db #0x80	; 128
   473D 00                 1859 	.db #0x00	; 0
   473E 03                 1860 	.db #0x03	; 3
   473F 02                 1861 	.db #0x02	; 2
   4740 00                 1862 	.db #0x00	; 0
   4741 02                 1863 	.db #0x02	; 2
   4742 33                 1864 	.db #0x33	; 51	'3'
   4743 22                 1865 	.db #0x22	; 34
   4744                    1866 _font_118:
   4744 00                 1867 	.db #0x00	; 0
   4745 00                 1868 	.db #0x00	; 0
   4746 C0                 1869 	.db #0xc0	; 192
   4747 80                 1870 	.db #0x80	; 128
   4748 80                 1871 	.db #0x80	; 128
   4749 00                 1872 	.db #0x00	; 0
   474A 03                 1873 	.db #0x03	; 3
   474B 02                 1874 	.db #0x02	; 2
   474C 02                 1875 	.db #0x02	; 2
   474D 02                 1876 	.db #0x02	; 2
   474E 33                 1877 	.db #0x33	; 51	'3'
   474F 22                 1878 	.db #0x22	; 34
   4750                    1879 _font_119:
   4750 00                 1880 	.db #0x00	; 0
   4751 00                 1881 	.db #0x00	; 0
   4752 C0                 1882 	.db #0xc0	; 192
   4753 80                 1883 	.db #0x80	; 128
   4754 00                 1884 	.db #0x00	; 0
   4755 80                 1885 	.db #0x80	; 128
   4756 00                 1886 	.db #0x00	; 0
   4757 02                 1887 	.db #0x02	; 2
   4758 00                 1888 	.db #0x00	; 0
   4759 02                 1889 	.db #0x02	; 2
   475A 00                 1890 	.db #0x00	; 0
   475B 22                 1891 	.db #0x22	; 34
   475C                    1892 _font_120:
   475C 00                 1893 	.db #0x00	; 0
   475D 00                 1894 	.db #0x00	; 0
   475E C0                 1895 	.db #0xc0	; 192
   475F 80                 1896 	.db #0x80	; 128
   4760 80                 1897 	.db #0x80	; 128
   4761 80                 1898 	.db #0x80	; 128
   4762 03                 1899 	.db #0x03	; 3
   4763 02                 1900 	.db #0x02	; 2
   4764 02                 1901 	.db #0x02	; 2
   4765 02                 1902 	.db #0x02	; 2
   4766 33                 1903 	.db #0x33	; 51	'3'
   4767 22                 1904 	.db #0x22	; 34
   4768                    1905 _font_121:
   4768 00                 1906 	.db #0x00	; 0
   4769 00                 1907 	.db #0x00	; 0
   476A C0                 1908 	.db #0xc0	; 192
   476B 80                 1909 	.db #0x80	; 128
   476C 80                 1910 	.db #0x80	; 128
   476D 80                 1911 	.db #0x80	; 128
   476E 03                 1912 	.db #0x03	; 3
   476F 02                 1913 	.db #0x02	; 2
   4770 00                 1914 	.db #0x00	; 0
   4771 02                 1915 	.db #0x02	; 2
   4772 33                 1916 	.db #0x33	; 51	'3'
   4773 22                 1917 	.db #0x22	; 34
   4774                    1918 _font_122:
   4774 00                 1919 	.db #0x00	; 0
   4775 00                 1920 	.db #0x00	; 0
   4776 00                 1921 	.db #0x00	; 0
   4777 00                 1922 	.db #0x00	; 0
   4778 40                 1923 	.db #0x40	; 64
   4779 00                 1924 	.db #0x00	; 0
   477A 00                 1925 	.db #0x00	; 0
   477B 00                 1926 	.db #0x00	; 0
   477C 01                 1927 	.db #0x01	; 1
   477D 00                 1928 	.db #0x00	; 0
   477E 00                 1929 	.db #0x00	; 0
   477F 00                 1930 	.db #0x00	; 0
   4780                    1931 _font_123:
   4780 00                 1932 	.db #0x00	; 0
   4781 00                 1933 	.db #0x00	; 0
   4782 00                 1934 	.db #0x00	; 0
   4783 00                 1935 	.db #0x00	; 0
   4784 40                 1936 	.db #0x40	; 64
   4785 00                 1937 	.db #0x00	; 0
   4786 00                 1938 	.db #0x00	; 0
   4787 00                 1939 	.db #0x00	; 0
   4788 01                 1940 	.db #0x01	; 1
   4789 00                 1941 	.db #0x00	; 0
   478A 22                 1942 	.db #0x22	; 34
   478B 00                 1943 	.db #0x00	; 0
   478C                    1944 _font_124:
   478C 00                 1945 	.db #0x00	; 0
   478D 00                 1946 	.db #0x00	; 0
   478E 00                 1947 	.db #0x00	; 0
   478F 80                 1948 	.db #0x80	; 128
   4790 40                 1949 	.db #0x40	; 64
   4791 00                 1950 	.db #0x00	; 0
   4792 02                 1951 	.db #0x02	; 2
   4793 00                 1952 	.db #0x00	; 0
   4794 01                 1953 	.db #0x01	; 1
   4795 00                 1954 	.db #0x00	; 0
   4796 00                 1955 	.db #0x00	; 0
   4797 22                 1956 	.db #0x22	; 34
   4798                    1957 _font_125:
   4798 00                 1958 	.db #0x00	; 0
   4799 00                 1959 	.db #0x00	; 0
   479A 00                 1960 	.db #0x00	; 0
   479B 00                 1961 	.db #0x00	; 0
   479C C0                 1962 	.db #0xc0	; 192
   479D 80                 1963 	.db #0x80	; 128
   479E 00                 1964 	.db #0x00	; 0
   479F 00                 1965 	.db #0x00	; 0
   47A0 03                 1966 	.db #0x03	; 3
   47A1 02                 1967 	.db #0x02	; 2
   47A2 00                 1968 	.db #0x00	; 0
   47A3 00                 1969 	.db #0x00	; 0
   47A4                    1970 _font_126:
   47A4 00                 1971 	.db #0x00	; 0
   47A5 00                 1972 	.db #0x00	; 0
   47A6 80                 1973 	.db #0x80	; 128
   47A7 00                 1974 	.db #0x00	; 0
   47A8 40                 1975 	.db #0x40	; 64
   47A9 00                 1976 	.db #0x00	; 0
   47AA 00                 1977 	.db #0x00	; 0
   47AB 02                 1978 	.db #0x02	; 2
   47AC 01                 1979 	.db #0x01	; 1
   47AD 00                 1980 	.db #0x00	; 0
   47AE 22                 1981 	.db #0x22	; 34
   47AF 00                 1982 	.db #0x00	; 0
   47B0                    1983 _font_127:
   47B0 00                 1984 	.db #0x00	; 0
   47B1 00                 1985 	.db #0x00	; 0
   47B2 40                 1986 	.db #0x40	; 64
   47B3 80                 1987 	.db #0x80	; 128
   47B4 00                 1988 	.db #0x00	; 0
   47B5 80                 1989 	.db #0x80	; 128
   47B6 01                 1990 	.db #0x01	; 1
   47B7 00                 1991 	.db #0x00	; 0
   47B8 00                 1992 	.db #0x00	; 0
   47B9 00                 1993 	.db #0x00	; 0
   47BA 11                 1994 	.db #0x11	; 17
   47BB 00                 1995 	.db #0x00	; 0
   47BC                    1996 _font_128:
   47BC 00                 1997 	.db #0x00	; 0
   47BD 00                 1998 	.db #0x00	; 0
   47BE 40                 1999 	.db #0x40	; 64
   47BF 00                 2000 	.db #0x00	; 0
   47C0 80                 2001 	.db #0x80	; 128
   47C1 80                 2002 	.db #0x80	; 128
   47C2 03                 2003 	.db #0x03	; 3
   47C3 02                 2004 	.db #0x02	; 2
   47C4 02                 2005 	.db #0x02	; 2
   47C5 00                 2006 	.db #0x00	; 0
   47C6 11                 2007 	.db #0x11	; 17
   47C7 22                 2008 	.db #0x22	; 34
   47C8                    2009 _font_129:
   47C8 00                 2010 	.db #0x00	; 0
   47C9 00                 2011 	.db #0x00	; 0
   47CA C0                 2012 	.db #0xc0	; 192
   47CB 80                 2013 	.db #0x80	; 128
   47CC 80                 2014 	.db #0x80	; 128
   47CD 80                 2015 	.db #0x80	; 128
   47CE 03                 2016 	.db #0x03	; 3
   47CF 02                 2017 	.db #0x02	; 2
   47D0 02                 2018 	.db #0x02	; 2
   47D1 02                 2019 	.db #0x02	; 2
   47D2 22                 2020 	.db #0x22	; 34
   47D3 22                 2021 	.db #0x22	; 34
   47D4                    2022 _font_130:
   47D4 00                 2023 	.db #0x00	; 0
   47D5 00                 2024 	.db #0x00	; 0
   47D6 C0                 2025 	.db #0xc0	; 192
   47D7 00                 2026 	.db #0x00	; 0
   47D8 80                 2027 	.db #0x80	; 128
   47D9 80                 2028 	.db #0x80	; 128
   47DA 03                 2029 	.db #0x03	; 3
   47DB 00                 2030 	.db #0x00	; 0
   47DC 02                 2031 	.db #0x02	; 2
   47DD 02                 2032 	.db #0x02	; 2
   47DE 33                 2033 	.db #0x33	; 51	'3'
   47DF 00                 2034 	.db #0x00	; 0
   47E0                    2035 _font_131:
   47E0 00                 2036 	.db #0x00	; 0
   47E1 00                 2037 	.db #0x00	; 0
   47E2 C0                 2038 	.db #0xc0	; 192
   47E3 80                 2039 	.db #0x80	; 128
   47E4 80                 2040 	.db #0x80	; 128
   47E5 00                 2041 	.db #0x00	; 0
   47E6 02                 2042 	.db #0x02	; 2
   47E7 00                 2043 	.db #0x00	; 0
   47E8 02                 2044 	.db #0x02	; 2
   47E9 00                 2045 	.db #0x00	; 0
   47EA 33                 2046 	.db #0x33	; 51	'3'
   47EB 22                 2047 	.db #0x22	; 34
   47EC                    2048 _font_132:
   47EC 00                 2049 	.db #0x00	; 0
   47ED 00                 2050 	.db #0x00	; 0
   47EE C0                 2051 	.db #0xc0	; 192
   47EF 00                 2052 	.db #0x00	; 0
   47F0 80                 2053 	.db #0x80	; 128
   47F1 80                 2054 	.db #0x80	; 128
   47F2 02                 2055 	.db #0x02	; 2
   47F3 02                 2056 	.db #0x02	; 2
   47F4 02                 2057 	.db #0x02	; 2
   47F5 02                 2058 	.db #0x02	; 2
   47F6 33                 2059 	.db #0x33	; 51	'3'
   47F7 00                 2060 	.db #0x00	; 0
   47F8                    2061 _font_133:
   47F8 00                 2062 	.db #0x00	; 0
   47F9 00                 2063 	.db #0x00	; 0
   47FA C0                 2064 	.db #0xc0	; 192
   47FB 80                 2065 	.db #0x80	; 128
   47FC 80                 2066 	.db #0x80	; 128
   47FD 00                 2067 	.db #0x00	; 0
   47FE 03                 2068 	.db #0x03	; 3
   47FF 00                 2069 	.db #0x00	; 0
   4800 02                 2070 	.db #0x02	; 2
   4801 00                 2071 	.db #0x00	; 0
   4802 33                 2072 	.db #0x33	; 51	'3'
   4803 22                 2073 	.db #0x22	; 34
   4804                    2074 _font_134:
   4804 00                 2075 	.db #0x00	; 0
   4805 00                 2076 	.db #0x00	; 0
   4806 C0                 2077 	.db #0xc0	; 192
   4807 80                 2078 	.db #0x80	; 128
   4808 80                 2079 	.db #0x80	; 128
   4809 00                 2080 	.db #0x00	; 0
   480A 03                 2081 	.db #0x03	; 3
   480B 00                 2082 	.db #0x00	; 0
   480C 02                 2083 	.db #0x02	; 2
   480D 00                 2084 	.db #0x00	; 0
   480E 22                 2085 	.db #0x22	; 34
   480F 00                 2086 	.db #0x00	; 0
   4810                    2087 _font_135:
   4810 00                 2088 	.db #0x00	; 0
   4811 00                 2089 	.db #0x00	; 0
   4812 C0                 2090 	.db #0xc0	; 192
   4813 80                 2091 	.db #0x80	; 128
   4814 80                 2092 	.db #0x80	; 128
   4815 00                 2093 	.db #0x00	; 0
   4816 02                 2094 	.db #0x02	; 2
   4817 00                 2095 	.db #0x00	; 0
   4818 02                 2096 	.db #0x02	; 2
   4819 02                 2097 	.db #0x02	; 2
   481A 33                 2098 	.db #0x33	; 51	'3'
   481B 22                 2099 	.db #0x22	; 34
   481C                    2100 _font_136:
   481C 00                 2101 	.db #0x00	; 0
   481D 00                 2102 	.db #0x00	; 0
   481E 80                 2103 	.db #0x80	; 128
   481F 80                 2104 	.db #0x80	; 128
   4820 80                 2105 	.db #0x80	; 128
   4821 80                 2106 	.db #0x80	; 128
   4822 03                 2107 	.db #0x03	; 3
   4823 02                 2108 	.db #0x02	; 2
   4824 02                 2109 	.db #0x02	; 2
   4825 02                 2110 	.db #0x02	; 2
   4826 22                 2111 	.db #0x22	; 34
   4827 22                 2112 	.db #0x22	; 34
   4828                    2113 _font_137:
   4828 00                 2114 	.db #0x00	; 0
   4829 00                 2115 	.db #0x00	; 0
   482A C0                 2116 	.db #0xc0	; 192
   482B 80                 2117 	.db #0x80	; 128
   482C 40                 2118 	.db #0x40	; 64
   482D 00                 2119 	.db #0x00	; 0
   482E 01                 2120 	.db #0x01	; 1
   482F 00                 2121 	.db #0x00	; 0
   4830 01                 2122 	.db #0x01	; 1
   4831 00                 2123 	.db #0x00	; 0
   4832 33                 2124 	.db #0x33	; 51	'3'
   4833 22                 2125 	.db #0x22	; 34
   4834                    2126 _font_138:
   4834 00                 2127 	.db #0x00	; 0
   4835 00                 2128 	.db #0x00	; 0
   4836 C0                 2129 	.db #0xc0	; 192
   4837 80                 2130 	.db #0x80	; 128
   4838 40                 2131 	.db #0x40	; 64
   4839 00                 2132 	.db #0x00	; 0
   483A 01                 2133 	.db #0x01	; 1
   483B 00                 2134 	.db #0x00	; 0
   483C 01                 2135 	.db #0x01	; 1
   483D 00                 2136 	.db #0x00	; 0
   483E 33                 2137 	.db #0x33	; 51	'3'
   483F 00                 2138 	.db #0x00	; 0
   4840                    2139 _font_139:
   4840 00                 2140 	.db #0x00	; 0
   4841 00                 2141 	.db #0x00	; 0
   4842 80                 2142 	.db #0x80	; 128
   4843 80                 2143 	.db #0x80	; 128
   4844 80                 2144 	.db #0x80	; 128
   4845 80                 2145 	.db #0x80	; 128
   4846 03                 2146 	.db #0x03	; 3
   4847 00                 2147 	.db #0x00	; 0
   4848 02                 2148 	.db #0x02	; 2
   4849 02                 2149 	.db #0x02	; 2
   484A 22                 2150 	.db #0x22	; 34
   484B 22                 2151 	.db #0x22	; 34
   484C                    2152 _font_140:
   484C 00                 2153 	.db #0x00	; 0
   484D 00                 2154 	.db #0x00	; 0
   484E 80                 2155 	.db #0x80	; 128
   484F 00                 2156 	.db #0x00	; 0
   4850 80                 2157 	.db #0x80	; 128
   4851 00                 2158 	.db #0x00	; 0
   4852 02                 2159 	.db #0x02	; 2
   4853 00                 2160 	.db #0x00	; 0
   4854 02                 2161 	.db #0x02	; 2
   4855 00                 2162 	.db #0x00	; 0
   4856 33                 2163 	.db #0x33	; 51	'3'
   4857 22                 2164 	.db #0x22	; 34
   4858                    2165 _font_141:
   4858 00                 2166 	.db #0x00	; 0
   4859 00                 2167 	.db #0x00	; 0
   485A 80                 2168 	.db #0x80	; 128
   485B 80                 2169 	.db #0x80	; 128
   485C C0                 2170 	.db #0xc0	; 192
   485D 80                 2171 	.db #0x80	; 128
   485E 02                 2172 	.db #0x02	; 2
   485F 02                 2173 	.db #0x02	; 2
   4860 02                 2174 	.db #0x02	; 2
   4861 02                 2175 	.db #0x02	; 2
   4862 22                 2176 	.db #0x22	; 34
   4863 22                 2177 	.db #0x22	; 34
   4864                    2178 _font_142:
   4864 00                 2179 	.db #0x00	; 0
   4865 00                 2180 	.db #0x00	; 0
   4866 C0                 2181 	.db #0xc0	; 192
   4867 80                 2182 	.db #0x80	; 128
   4868 80                 2183 	.db #0x80	; 128
   4869 80                 2184 	.db #0x80	; 128
   486A 02                 2185 	.db #0x02	; 2
   486B 02                 2186 	.db #0x02	; 2
   486C 02                 2187 	.db #0x02	; 2
   486D 02                 2188 	.db #0x02	; 2
   486E 22                 2189 	.db #0x22	; 34
   486F 22                 2190 	.db #0x22	; 34
   4870                    2191 _font_143:
   4870 00                 2192 	.db #0x00	; 0
   4871 00                 2193 	.db #0x00	; 0
   4872 C0                 2194 	.db #0xc0	; 192
   4873 80                 2195 	.db #0x80	; 128
   4874 80                 2196 	.db #0x80	; 128
   4875 80                 2197 	.db #0x80	; 128
   4876 02                 2198 	.db #0x02	; 2
   4877 02                 2199 	.db #0x02	; 2
   4878 02                 2200 	.db #0x02	; 2
   4879 02                 2201 	.db #0x02	; 2
   487A 33                 2202 	.db #0x33	; 51	'3'
   487B 22                 2203 	.db #0x22	; 34
   487C                    2204 _font_144:
   487C 00                 2205 	.db #0x00	; 0
   487D 00                 2206 	.db #0x00	; 0
   487E C0                 2207 	.db #0xc0	; 192
   487F 80                 2208 	.db #0x80	; 128
   4880 80                 2209 	.db #0x80	; 128
   4881 80                 2210 	.db #0x80	; 128
   4882 03                 2211 	.db #0x03	; 3
   4883 02                 2212 	.db #0x02	; 2
   4884 02                 2213 	.db #0x02	; 2
   4885 00                 2214 	.db #0x00	; 0
   4886 22                 2215 	.db #0x22	; 34
   4887 00                 2216 	.db #0x00	; 0
   4888                    2217 _font_145:
   4888 00                 2218 	.db #0x00	; 0
   4889 00                 2219 	.db #0x00	; 0
   488A C0                 2220 	.db #0xc0	; 192
   488B 80                 2221 	.db #0x80	; 128
   488C 80                 2222 	.db #0x80	; 128
   488D 80                 2223 	.db #0x80	; 128
   488E 02                 2224 	.db #0x02	; 2
   488F 02                 2225 	.db #0x02	; 2
   4890 02                 2226 	.db #0x02	; 2
   4891 02                 2227 	.db #0x02	; 2
   4892 33                 2228 	.db #0x33	; 51	'3'
   4893 00                 2229 	.db #0x00	; 0
   4894                    2230 _font_146:
   4894 00                 2231 	.db #0x00	; 0
   4895 00                 2232 	.db #0x00	; 0
   4896 C0                 2233 	.db #0xc0	; 192
   4897 80                 2234 	.db #0x80	; 128
   4898 80                 2235 	.db #0x80	; 128
   4899 80                 2236 	.db #0x80	; 128
   489A 03                 2237 	.db #0x03	; 3
   489B 00                 2238 	.db #0x00	; 0
   489C 02                 2239 	.db #0x02	; 2
   489D 02                 2240 	.db #0x02	; 2
   489E 22                 2241 	.db #0x22	; 34
   489F 22                 2242 	.db #0x22	; 34
   48A0                    2243 _font_147:
   48A0 00                 2244 	.db #0x00	; 0
   48A1 00                 2245 	.db #0x00	; 0
   48A2 40                 2246 	.db #0x40	; 64
   48A3 80                 2247 	.db #0x80	; 128
   48A4 80                 2248 	.db #0x80	; 128
   48A5 00                 2249 	.db #0x00	; 0
   48A6 01                 2250 	.db #0x01	; 1
   48A7 00                 2251 	.db #0x00	; 0
   48A8 00                 2252 	.db #0x00	; 0
   48A9 02                 2253 	.db #0x02	; 2
   48AA 33                 2254 	.db #0x33	; 51	'3'
   48AB 00                 2255 	.db #0x00	; 0
   48AC                    2256 _font_148:
   48AC 00                 2257 	.db #0x00	; 0
   48AD 00                 2258 	.db #0x00	; 0
   48AE C0                 2259 	.db #0xc0	; 192
   48AF 80                 2260 	.db #0x80	; 128
   48B0 40                 2261 	.db #0x40	; 64
   48B1 00                 2262 	.db #0x00	; 0
   48B2 01                 2263 	.db #0x01	; 1
   48B3 00                 2264 	.db #0x00	; 0
   48B4 01                 2265 	.db #0x01	; 1
   48B5 00                 2266 	.db #0x00	; 0
   48B6 11                 2267 	.db #0x11	; 17
   48B7 00                 2268 	.db #0x00	; 0
   48B8                    2269 _font_149:
   48B8 00                 2270 	.db #0x00	; 0
   48B9 00                 2271 	.db #0x00	; 0
   48BA 80                 2272 	.db #0x80	; 128
   48BB 80                 2273 	.db #0x80	; 128
   48BC 80                 2274 	.db #0x80	; 128
   48BD 80                 2275 	.db #0x80	; 128
   48BE 02                 2276 	.db #0x02	; 2
   48BF 02                 2277 	.db #0x02	; 2
   48C0 02                 2278 	.db #0x02	; 2
   48C1 02                 2279 	.db #0x02	; 2
   48C2 33                 2280 	.db #0x33	; 51	'3'
   48C3 22                 2281 	.db #0x22	; 34
   48C4                    2282 _font_150:
   48C4 00                 2283 	.db #0x00	; 0
   48C5 00                 2284 	.db #0x00	; 0
   48C6 80                 2285 	.db #0x80	; 128
   48C7 80                 2286 	.db #0x80	; 128
   48C8 80                 2287 	.db #0x80	; 128
   48C9 80                 2288 	.db #0x80	; 128
   48CA 02                 2289 	.db #0x02	; 2
   48CB 02                 2290 	.db #0x02	; 2
   48CC 01                 2291 	.db #0x01	; 1
   48CD 00                 2292 	.db #0x00	; 0
   48CE 11                 2293 	.db #0x11	; 17
   48CF 00                 2294 	.db #0x00	; 0
   48D0                    2295 _font_151:
   48D0 00                 2296 	.db #0x00	; 0
   48D1 00                 2297 	.db #0x00	; 0
   48D2 80                 2298 	.db #0x80	; 128
   48D3 80                 2299 	.db #0x80	; 128
   48D4 80                 2300 	.db #0x80	; 128
   48D5 80                 2301 	.db #0x80	; 128
   48D6 02                 2302 	.db #0x02	; 2
   48D7 02                 2303 	.db #0x02	; 2
   48D8 03                 2304 	.db #0x03	; 3
   48D9 02                 2305 	.db #0x02	; 2
   48DA 22                 2306 	.db #0x22	; 34
   48DB 22                 2307 	.db #0x22	; 34
   48DC                    2308 _font_152:
   48DC 00                 2309 	.db #0x00	; 0
   48DD 00                 2310 	.db #0x00	; 0
   48DE 80                 2311 	.db #0x80	; 128
   48DF 80                 2312 	.db #0x80	; 128
   48E0 80                 2313 	.db #0x80	; 128
   48E1 80                 2314 	.db #0x80	; 128
   48E2 01                 2315 	.db #0x01	; 1
   48E3 00                 2316 	.db #0x00	; 0
   48E4 02                 2317 	.db #0x02	; 2
   48E5 02                 2318 	.db #0x02	; 2
   48E6 22                 2319 	.db #0x22	; 34
   48E7 22                 2320 	.db #0x22	; 34
   48E8                    2321 _font_153:
   48E8 00                 2322 	.db #0x00	; 0
   48E9 00                 2323 	.db #0x00	; 0
   48EA 80                 2324 	.db #0x80	; 128
   48EB 80                 2325 	.db #0x80	; 128
   48EC 80                 2326 	.db #0x80	; 128
   48ED 80                 2327 	.db #0x80	; 128
   48EE 03                 2328 	.db #0x03	; 3
   48EF 02                 2329 	.db #0x02	; 2
   48F0 01                 2330 	.db #0x01	; 1
   48F1 00                 2331 	.db #0x00	; 0
   48F2 11                 2332 	.db #0x11	; 17
   48F3 00                 2333 	.db #0x00	; 0
   48F4                    2334 _font_154:
   48F4 00                 2335 	.db #0x00	; 0
   48F5 00                 2336 	.db #0x00	; 0
   48F6 C0                 2337 	.db #0xc0	; 192
   48F7 80                 2338 	.db #0x80	; 128
   48F8 00                 2339 	.db #0x00	; 0
   48F9 80                 2340 	.db #0x80	; 128
   48FA 01                 2341 	.db #0x01	; 1
   48FB 00                 2342 	.db #0x00	; 0
   48FC 02                 2343 	.db #0x02	; 2
   48FD 00                 2344 	.db #0x00	; 0
   48FE 33                 2345 	.db #0x33	; 51	'3'
   48FF 22                 2346 	.db #0x22	; 34
   4900                    2347 _font_155:
   4900 00                 2348 	.db #0x00	; 0
   4901 00                 2349 	.db #0x00	; 0
   4902 40                 2350 	.db #0x40	; 64
   4903 80                 2351 	.db #0x80	; 128
   4904 40                 2352 	.db #0x40	; 64
   4905 00                 2353 	.db #0x00	; 0
   4906 01                 2354 	.db #0x01	; 1
   4907 00                 2355 	.db #0x00	; 0
   4908 01                 2356 	.db #0x01	; 1
   4909 00                 2357 	.db #0x00	; 0
   490A 11                 2358 	.db #0x11	; 17
   490B 22                 2359 	.db #0x22	; 34
   490C                    2360 _font_156:
   490C 00                 2361 	.db #0x00	; 0
   490D 00                 2362 	.db #0x00	; 0
   490E 80                 2363 	.db #0x80	; 128
   490F 00                 2364 	.db #0x00	; 0
   4910 80                 2365 	.db #0x80	; 128
   4911 00                 2366 	.db #0x00	; 0
   4912 01                 2367 	.db #0x01	; 1
   4913 00                 2368 	.db #0x00	; 0
   4914 00                 2369 	.db #0x00	; 0
   4915 02                 2370 	.db #0x02	; 2
   4916 00                 2371 	.db #0x00	; 0
   4917 22                 2372 	.db #0x22	; 34
   4918                    2373 _font_157:
   4918 00                 2374 	.db #0x00	; 0
   4919 00                 2375 	.db #0x00	; 0
   491A 40                 2376 	.db #0x40	; 64
   491B 80                 2377 	.db #0x80	; 128
   491C 00                 2378 	.db #0x00	; 0
   491D 80                 2379 	.db #0x80	; 128
   491E 00                 2380 	.db #0x00	; 0
   491F 02                 2381 	.db #0x02	; 2
   4920 00                 2382 	.db #0x00	; 0
   4921 02                 2383 	.db #0x02	; 2
   4922 11                 2384 	.db #0x11	; 17
   4923 22                 2385 	.db #0x22	; 34
   4924                    2386 _font_158:
   4924 00                 2387 	.db #0x00	; 0
   4925 00                 2388 	.db #0x00	; 0
   4926 40                 2389 	.db #0x40	; 64
   4927 00                 2390 	.db #0x00	; 0
   4928 80                 2391 	.db #0x80	; 128
   4929 80                 2392 	.db #0x80	; 128
   492A 00                 2393 	.db #0x00	; 0
   492B 00                 2394 	.db #0x00	; 0
   492C 00                 2395 	.db #0x00	; 0
   492D 00                 2396 	.db #0x00	; 0
   492E 00                 2397 	.db #0x00	; 0
   492F 00                 2398 	.db #0x00	; 0
   4930                    2399 _font_159:
   4930 00                 2400 	.db #0x00	; 0
   4931 00                 2401 	.db #0x00	; 0
   4932 00                 2402 	.db #0x00	; 0
   4933 00                 2403 	.db #0x00	; 0
   4934 00                 2404 	.db #0x00	; 0
   4935 00                 2405 	.db #0x00	; 0
   4936 00                 2406 	.db #0x00	; 0
   4937 00                 2407 	.db #0x00	; 0
   4938 00                 2408 	.db #0x00	; 0
   4939 00                 2409 	.db #0x00	; 0
   493A 33                 2410 	.db #0x33	; 51	'3'
   493B 22                 2411 	.db #0x22	; 34
   493C                    2412 _font_160:
   493C 00                 2413 	.db #0x00	; 0
   493D 00                 2414 	.db #0x00	; 0
   493E 40                 2415 	.db #0x40	; 64
   493F 00                 2416 	.db #0x00	; 0
   4940 00                 2417 	.db #0x00	; 0
   4941 80                 2418 	.db #0x80	; 128
   4942 00                 2419 	.db #0x00	; 0
   4943 00                 2420 	.db #0x00	; 0
   4944 00                 2421 	.db #0x00	; 0
   4945 00                 2422 	.db #0x00	; 0
   4946 00                 2423 	.db #0x00	; 0
   4947 00                 2424 	.db #0x00	; 0
   4948                    2425 _font_161:
   4948 00                 2426 	.db #0x00	; 0
   4949 00                 2427 	.db #0x00	; 0
   494A C0                 2428 	.db #0xc0	; 192
   494B 80                 2429 	.db #0x80	; 128
   494C 80                 2430 	.db #0x80	; 128
   494D 80                 2431 	.db #0x80	; 128
   494E 03                 2432 	.db #0x03	; 3
   494F 02                 2433 	.db #0x02	; 2
   4950 02                 2434 	.db #0x02	; 2
   4951 02                 2435 	.db #0x02	; 2
   4952 22                 2436 	.db #0x22	; 34
   4953 22                 2437 	.db #0x22	; 34
   4954                    2438 _font_162:
   4954 00                 2439 	.db #0x00	; 0
   4955 00                 2440 	.db #0x00	; 0
   4956 C0                 2441 	.db #0xc0	; 192
   4957 00                 2442 	.db #0x00	; 0
   4958 80                 2443 	.db #0x80	; 128
   4959 80                 2444 	.db #0x80	; 128
   495A 03                 2445 	.db #0x03	; 3
   495B 00                 2446 	.db #0x00	; 0
   495C 02                 2447 	.db #0x02	; 2
   495D 02                 2448 	.db #0x02	; 2
   495E 33                 2449 	.db #0x33	; 51	'3'
   495F 00                 2450 	.db #0x00	; 0
   4960                    2451 _font_163:
   4960 00                 2452 	.db #0x00	; 0
   4961 00                 2453 	.db #0x00	; 0
   4962 C0                 2454 	.db #0xc0	; 192
   4963 80                 2455 	.db #0x80	; 128
   4964 80                 2456 	.db #0x80	; 128
   4965 00                 2457 	.db #0x00	; 0
   4966 02                 2458 	.db #0x02	; 2
   4967 00                 2459 	.db #0x00	; 0
   4968 02                 2460 	.db #0x02	; 2
   4969 00                 2461 	.db #0x00	; 0
   496A 33                 2462 	.db #0x33	; 51	'3'
   496B 22                 2463 	.db #0x22	; 34
   496C                    2464 _font_164:
   496C 00                 2465 	.db #0x00	; 0
   496D 00                 2466 	.db #0x00	; 0
   496E C0                 2467 	.db #0xc0	; 192
   496F 00                 2468 	.db #0x00	; 0
   4970 80                 2469 	.db #0x80	; 128
   4971 80                 2470 	.db #0x80	; 128
   4972 02                 2471 	.db #0x02	; 2
   4973 02                 2472 	.db #0x02	; 2
   4974 02                 2473 	.db #0x02	; 2
   4975 02                 2474 	.db #0x02	; 2
   4976 33                 2475 	.db #0x33	; 51	'3'
   4977 00                 2476 	.db #0x00	; 0
   4978                    2477 _font_165:
   4978 00                 2478 	.db #0x00	; 0
   4979 00                 2479 	.db #0x00	; 0
   497A C0                 2480 	.db #0xc0	; 192
   497B 80                 2481 	.db #0x80	; 128
   497C 80                 2482 	.db #0x80	; 128
   497D 00                 2483 	.db #0x00	; 0
   497E 03                 2484 	.db #0x03	; 3
   497F 00                 2485 	.db #0x00	; 0
   4980 02                 2486 	.db #0x02	; 2
   4981 00                 2487 	.db #0x00	; 0
   4982 33                 2488 	.db #0x33	; 51	'3'
   4983 22                 2489 	.db #0x22	; 34
   4984                    2490 _font_166:
   4984 00                 2491 	.db #0x00	; 0
   4985 00                 2492 	.db #0x00	; 0
   4986 C0                 2493 	.db #0xc0	; 192
   4987 80                 2494 	.db #0x80	; 128
   4988 80                 2495 	.db #0x80	; 128
   4989 00                 2496 	.db #0x00	; 0
   498A 03                 2497 	.db #0x03	; 3
   498B 00                 2498 	.db #0x00	; 0
   498C 02                 2499 	.db #0x02	; 2
   498D 00                 2500 	.db #0x00	; 0
   498E 22                 2501 	.db #0x22	; 34
   498F 00                 2502 	.db #0x00	; 0
   4990                    2503 _font_167:
   4990 00                 2504 	.db #0x00	; 0
   4991 00                 2505 	.db #0x00	; 0
   4992 C0                 2506 	.db #0xc0	; 192
   4993 80                 2507 	.db #0x80	; 128
   4994 80                 2508 	.db #0x80	; 128
   4995 00                 2509 	.db #0x00	; 0
   4996 02                 2510 	.db #0x02	; 2
   4997 00                 2511 	.db #0x00	; 0
   4998 02                 2512 	.db #0x02	; 2
   4999 02                 2513 	.db #0x02	; 2
   499A 33                 2514 	.db #0x33	; 51	'3'
   499B 22                 2515 	.db #0x22	; 34
   499C                    2516 _font_168:
   499C 00                 2517 	.db #0x00	; 0
   499D 00                 2518 	.db #0x00	; 0
   499E 80                 2519 	.db #0x80	; 128
   499F 80                 2520 	.db #0x80	; 128
   49A0 80                 2521 	.db #0x80	; 128
   49A1 80                 2522 	.db #0x80	; 128
   49A2 03                 2523 	.db #0x03	; 3
   49A3 02                 2524 	.db #0x02	; 2
   49A4 02                 2525 	.db #0x02	; 2
   49A5 02                 2526 	.db #0x02	; 2
   49A6 22                 2527 	.db #0x22	; 34
   49A7 22                 2528 	.db #0x22	; 34
   49A8                    2529 _font_169:
   49A8 00                 2530 	.db #0x00	; 0
   49A9 00                 2531 	.db #0x00	; 0
   49AA C0                 2532 	.db #0xc0	; 192
   49AB 80                 2533 	.db #0x80	; 128
   49AC 40                 2534 	.db #0x40	; 64
   49AD 00                 2535 	.db #0x00	; 0
   49AE 01                 2536 	.db #0x01	; 1
   49AF 00                 2537 	.db #0x00	; 0
   49B0 01                 2538 	.db #0x01	; 1
   49B1 00                 2539 	.db #0x00	; 0
   49B2 33                 2540 	.db #0x33	; 51	'3'
   49B3 22                 2541 	.db #0x22	; 34
   49B4                    2542 _font_170:
   49B4 00                 2543 	.db #0x00	; 0
   49B5 00                 2544 	.db #0x00	; 0
   49B6 C0                 2545 	.db #0xc0	; 192
   49B7 80                 2546 	.db #0x80	; 128
   49B8 40                 2547 	.db #0x40	; 64
   49B9 00                 2548 	.db #0x00	; 0
   49BA 01                 2549 	.db #0x01	; 1
   49BB 00                 2550 	.db #0x00	; 0
   49BC 01                 2551 	.db #0x01	; 1
   49BD 00                 2552 	.db #0x00	; 0
   49BE 33                 2553 	.db #0x33	; 51	'3'
   49BF 00                 2554 	.db #0x00	; 0
   49C0                    2555 _font_171:
   49C0 00                 2556 	.db #0x00	; 0
   49C1 00                 2557 	.db #0x00	; 0
   49C2 80                 2558 	.db #0x80	; 128
   49C3 80                 2559 	.db #0x80	; 128
   49C4 80                 2560 	.db #0x80	; 128
   49C5 80                 2561 	.db #0x80	; 128
   49C6 03                 2562 	.db #0x03	; 3
   49C7 00                 2563 	.db #0x00	; 0
   49C8 02                 2564 	.db #0x02	; 2
   49C9 02                 2565 	.db #0x02	; 2
   49CA 22                 2566 	.db #0x22	; 34
   49CB 22                 2567 	.db #0x22	; 34
   49CC                    2568 _font_172:
   49CC 00                 2569 	.db #0x00	; 0
   49CD 00                 2570 	.db #0x00	; 0
   49CE 80                 2571 	.db #0x80	; 128
   49CF 00                 2572 	.db #0x00	; 0
   49D0 80                 2573 	.db #0x80	; 128
   49D1 00                 2574 	.db #0x00	; 0
   49D2 02                 2575 	.db #0x02	; 2
   49D3 00                 2576 	.db #0x00	; 0
   49D4 02                 2577 	.db #0x02	; 2
   49D5 00                 2578 	.db #0x00	; 0
   49D6 33                 2579 	.db #0x33	; 51	'3'
   49D7 22                 2580 	.db #0x22	; 34
   49D8                    2581 _font_173:
   49D8 00                 2582 	.db #0x00	; 0
   49D9 00                 2583 	.db #0x00	; 0
   49DA 80                 2584 	.db #0x80	; 128
   49DB 80                 2585 	.db #0x80	; 128
   49DC C0                 2586 	.db #0xc0	; 192
   49DD 80                 2587 	.db #0x80	; 128
   49DE 02                 2588 	.db #0x02	; 2
   49DF 02                 2589 	.db #0x02	; 2
   49E0 02                 2590 	.db #0x02	; 2
   49E1 02                 2591 	.db #0x02	; 2
   49E2 22                 2592 	.db #0x22	; 34
   49E3 22                 2593 	.db #0x22	; 34
   49E4                    2594 _font_174:
   49E4 00                 2595 	.db #0x00	; 0
   49E5 00                 2596 	.db #0x00	; 0
   49E6 C0                 2597 	.db #0xc0	; 192
   49E7 80                 2598 	.db #0x80	; 128
   49E8 80                 2599 	.db #0x80	; 128
   49E9 80                 2600 	.db #0x80	; 128
   49EA 02                 2601 	.db #0x02	; 2
   49EB 02                 2602 	.db #0x02	; 2
   49EC 02                 2603 	.db #0x02	; 2
   49ED 02                 2604 	.db #0x02	; 2
   49EE 22                 2605 	.db #0x22	; 34
   49EF 22                 2606 	.db #0x22	; 34
   49F0                    2607 _font_175:
   49F0 00                 2608 	.db #0x00	; 0
   49F1 00                 2609 	.db #0x00	; 0
   49F2 C0                 2610 	.db #0xc0	; 192
   49F3 80                 2611 	.db #0x80	; 128
   49F4 80                 2612 	.db #0x80	; 128
   49F5 80                 2613 	.db #0x80	; 128
   49F6 02                 2614 	.db #0x02	; 2
   49F7 02                 2615 	.db #0x02	; 2
   49F8 02                 2616 	.db #0x02	; 2
   49F9 02                 2617 	.db #0x02	; 2
   49FA 33                 2618 	.db #0x33	; 51	'3'
   49FB 22                 2619 	.db #0x22	; 34
   49FC                    2620 _font_176:
   49FC 00                 2621 	.db #0x00	; 0
   49FD 00                 2622 	.db #0x00	; 0
   49FE C0                 2623 	.db #0xc0	; 192
   49FF 80                 2624 	.db #0x80	; 128
   4A00 80                 2625 	.db #0x80	; 128
   4A01 80                 2626 	.db #0x80	; 128
   4A02 03                 2627 	.db #0x03	; 3
   4A03 02                 2628 	.db #0x02	; 2
   4A04 02                 2629 	.db #0x02	; 2
   4A05 00                 2630 	.db #0x00	; 0
   4A06 22                 2631 	.db #0x22	; 34
   4A07 00                 2632 	.db #0x00	; 0
   4A08                    2633 _font_177:
   4A08 00                 2634 	.db #0x00	; 0
   4A09 00                 2635 	.db #0x00	; 0
   4A0A C0                 2636 	.db #0xc0	; 192
   4A0B 80                 2637 	.db #0x80	; 128
   4A0C 80                 2638 	.db #0x80	; 128
   4A0D 80                 2639 	.db #0x80	; 128
   4A0E 02                 2640 	.db #0x02	; 2
   4A0F 02                 2641 	.db #0x02	; 2
   4A10 02                 2642 	.db #0x02	; 2
   4A11 02                 2643 	.db #0x02	; 2
   4A12 33                 2644 	.db #0x33	; 51	'3'
   4A13 00                 2645 	.db #0x00	; 0
   4A14                    2646 _font_178:
   4A14 00                 2647 	.db #0x00	; 0
   4A15 00                 2648 	.db #0x00	; 0
   4A16 C0                 2649 	.db #0xc0	; 192
   4A17 80                 2650 	.db #0x80	; 128
   4A18 80                 2651 	.db #0x80	; 128
   4A19 80                 2652 	.db #0x80	; 128
   4A1A 03                 2653 	.db #0x03	; 3
   4A1B 00                 2654 	.db #0x00	; 0
   4A1C 02                 2655 	.db #0x02	; 2
   4A1D 02                 2656 	.db #0x02	; 2
   4A1E 22                 2657 	.db #0x22	; 34
   4A1F 22                 2658 	.db #0x22	; 34
   4A20                    2659 _font_179:
   4A20 00                 2660 	.db #0x00	; 0
   4A21 00                 2661 	.db #0x00	; 0
   4A22 40                 2662 	.db #0x40	; 64
   4A23 80                 2663 	.db #0x80	; 128
   4A24 80                 2664 	.db #0x80	; 128
   4A25 00                 2665 	.db #0x00	; 0
   4A26 01                 2666 	.db #0x01	; 1
   4A27 00                 2667 	.db #0x00	; 0
   4A28 00                 2668 	.db #0x00	; 0
   4A29 02                 2669 	.db #0x02	; 2
   4A2A 33                 2670 	.db #0x33	; 51	'3'
   4A2B 00                 2671 	.db #0x00	; 0
   4A2C                    2672 _font_180:
   4A2C 00                 2673 	.db #0x00	; 0
   4A2D 00                 2674 	.db #0x00	; 0
   4A2E C0                 2675 	.db #0xc0	; 192
   4A2F 80                 2676 	.db #0x80	; 128
   4A30 40                 2677 	.db #0x40	; 64
   4A31 00                 2678 	.db #0x00	; 0
   4A32 01                 2679 	.db #0x01	; 1
   4A33 00                 2680 	.db #0x00	; 0
   4A34 01                 2681 	.db #0x01	; 1
   4A35 00                 2682 	.db #0x00	; 0
   4A36 11                 2683 	.db #0x11	; 17
   4A37 00                 2684 	.db #0x00	; 0
   4A38                    2685 _font_181:
   4A38 00                 2686 	.db #0x00	; 0
   4A39 00                 2687 	.db #0x00	; 0
   4A3A 80                 2688 	.db #0x80	; 128
   4A3B 80                 2689 	.db #0x80	; 128
   4A3C 80                 2690 	.db #0x80	; 128
   4A3D 80                 2691 	.db #0x80	; 128
   4A3E 02                 2692 	.db #0x02	; 2
   4A3F 02                 2693 	.db #0x02	; 2
   4A40 02                 2694 	.db #0x02	; 2
   4A41 02                 2695 	.db #0x02	; 2
   4A42 33                 2696 	.db #0x33	; 51	'3'
   4A43 22                 2697 	.db #0x22	; 34
   4A44                    2698 _font_182:
   4A44 00                 2699 	.db #0x00	; 0
   4A45 00                 2700 	.db #0x00	; 0
   4A46 80                 2701 	.db #0x80	; 128
   4A47 80                 2702 	.db #0x80	; 128
   4A48 80                 2703 	.db #0x80	; 128
   4A49 80                 2704 	.db #0x80	; 128
   4A4A 02                 2705 	.db #0x02	; 2
   4A4B 02                 2706 	.db #0x02	; 2
   4A4C 01                 2707 	.db #0x01	; 1
   4A4D 00                 2708 	.db #0x00	; 0
   4A4E 11                 2709 	.db #0x11	; 17
   4A4F 00                 2710 	.db #0x00	; 0
   4A50                    2711 _font_183:
   4A50 00                 2712 	.db #0x00	; 0
   4A51 00                 2713 	.db #0x00	; 0
   4A52 80                 2714 	.db #0x80	; 128
   4A53 80                 2715 	.db #0x80	; 128
   4A54 80                 2716 	.db #0x80	; 128
   4A55 80                 2717 	.db #0x80	; 128
   4A56 02                 2718 	.db #0x02	; 2
   4A57 02                 2719 	.db #0x02	; 2
   4A58 03                 2720 	.db #0x03	; 3
   4A59 02                 2721 	.db #0x02	; 2
   4A5A 22                 2722 	.db #0x22	; 34
   4A5B 22                 2723 	.db #0x22	; 34
   4A5C                    2724 _font_184:
   4A5C 00                 2725 	.db #0x00	; 0
   4A5D 00                 2726 	.db #0x00	; 0
   4A5E 80                 2727 	.db #0x80	; 128
   4A5F 80                 2728 	.db #0x80	; 128
   4A60 80                 2729 	.db #0x80	; 128
   4A61 80                 2730 	.db #0x80	; 128
   4A62 01                 2731 	.db #0x01	; 1
   4A63 00                 2732 	.db #0x00	; 0
   4A64 02                 2733 	.db #0x02	; 2
   4A65 02                 2734 	.db #0x02	; 2
   4A66 22                 2735 	.db #0x22	; 34
   4A67 22                 2736 	.db #0x22	; 34
   4A68                    2737 _font_185:
   4A68 00                 2738 	.db #0x00	; 0
   4A69 00                 2739 	.db #0x00	; 0
   4A6A 80                 2740 	.db #0x80	; 128
   4A6B 80                 2741 	.db #0x80	; 128
   4A6C 80                 2742 	.db #0x80	; 128
   4A6D 80                 2743 	.db #0x80	; 128
   4A6E 03                 2744 	.db #0x03	; 3
   4A6F 02                 2745 	.db #0x02	; 2
   4A70 01                 2746 	.db #0x01	; 1
   4A71 00                 2747 	.db #0x00	; 0
   4A72 11                 2748 	.db #0x11	; 17
   4A73 00                 2749 	.db #0x00	; 0
   4A74                    2750 _font_186:
   4A74 00                 2751 	.db #0x00	; 0
   4A75 00                 2752 	.db #0x00	; 0
   4A76 C0                 2753 	.db #0xc0	; 192
   4A77 80                 2754 	.db #0x80	; 128
   4A78 00                 2755 	.db #0x00	; 0
   4A79 80                 2756 	.db #0x80	; 128
   4A7A 01                 2757 	.db #0x01	; 1
   4A7B 00                 2758 	.db #0x00	; 0
   4A7C 02                 2759 	.db #0x02	; 2
   4A7D 00                 2760 	.db #0x00	; 0
   4A7E 33                 2761 	.db #0x33	; 51	'3'
   4A7F 22                 2762 	.db #0x22	; 34
   4A80                    2763 _font_187:
   4A80 00                 2764 	.db #0x00	; 0
   4A81 00                 2765 	.db #0x00	; 0
   4A82 00                 2766 	.db #0x00	; 0
   4A83 80                 2767 	.db #0x80	; 128
   4A84 40                 2768 	.db #0x40	; 64
   4A85 00                 2769 	.db #0x00	; 0
   4A86 01                 2770 	.db #0x01	; 1
   4A87 00                 2771 	.db #0x00	; 0
   4A88 01                 2772 	.db #0x01	; 1
   4A89 00                 2773 	.db #0x00	; 0
   4A8A 00                 2774 	.db #0x00	; 0
   4A8B 22                 2775 	.db #0x22	; 34
   4A8C                    2776 _font_188:
   4A8C 00                 2777 	.db #0x00	; 0
   4A8D 00                 2778 	.db #0x00	; 0
   4A8E 40                 2779 	.db #0x40	; 64
   4A8F 00                 2780 	.db #0x00	; 0
   4A90 40                 2781 	.db #0x40	; 64
   4A91 00                 2782 	.db #0x00	; 0
   4A92 01                 2783 	.db #0x01	; 1
   4A93 00                 2784 	.db #0x00	; 0
   4A94 01                 2785 	.db #0x01	; 1
   4A95 00                 2786 	.db #0x00	; 0
   4A96 11                 2787 	.db #0x11	; 17
   4A97 00                 2788 	.db #0x00	; 0
   4A98                    2789 _font_189:
   4A98 00                 2790 	.db #0x00	; 0
   4A99 00                 2791 	.db #0x00	; 0
   4A9A 40                 2792 	.db #0x40	; 64
   4A9B 00                 2793 	.db #0x00	; 0
   4A9C 00                 2794 	.db #0x00	; 0
   4A9D 80                 2795 	.db #0x80	; 128
   4A9E 00                 2796 	.db #0x00	; 0
   4A9F 02                 2797 	.db #0x02	; 2
   4AA0 00                 2798 	.db #0x00	; 0
   4AA1 02                 2799 	.db #0x02	; 2
   4AA2 11                 2800 	.db #0x11	; 17
   4AA3 00                 2801 	.db #0x00	; 0
   4AA4                    2802 _font_190:
   4AA4 00                 2803 	.db #0x00	; 0
   4AA5 00                 2804 	.db #0x00	; 0
   4AA6 40                 2805 	.db #0x40	; 64
   4AA7 80                 2806 	.db #0x80	; 128
   4AA8 80                 2807 	.db #0x80	; 128
   4AA9 80                 2808 	.db #0x80	; 128
   4AAA 00                 2809 	.db #0x00	; 0
   4AAB 00                 2810 	.db #0x00	; 0
   4AAC 00                 2811 	.db #0x00	; 0
   4AAD 00                 2812 	.db #0x00	; 0
   4AAE 00                 2813 	.db #0x00	; 0
   4AAF 00                 2814 	.db #0x00	; 0
   4AB0                    2815 _font_191:
   4AB0 00                 2816 	.db #0x00	; 0
   4AB1 00                 2817 	.db #0x00	; 0
   4AB2 00                 2818 	.db #0x00	; 0
   4AB3 00                 2819 	.db #0x00	; 0
   4AB4 00                 2820 	.db #0x00	; 0
   4AB5 00                 2821 	.db #0x00	; 0
   4AB6 00                 2822 	.db #0x00	; 0
   4AB7 00                 2823 	.db #0x00	; 0
   4AB8 00                 2824 	.db #0x00	; 0
   4AB9 00                 2825 	.db #0x00	; 0
   4ABA 00                 2826 	.db #0x00	; 0
   4ABB 00                 2827 	.db #0x00	; 0
   4ABC                    2828 _font_192:
   4ABC 00                 2829 	.db #0x00	; 0
   4ABD 00                 2830 	.db #0x00	; 0
   4ABE 00                 2831 	.db #0x00	; 0
   4ABF 00                 2832 	.db #0x00	; 0
   4AC0 00                 2833 	.db #0x00	; 0
   4AC1 00                 2834 	.db #0x00	; 0
   4AC2 00                 2835 	.db #0x00	; 0
   4AC3 00                 2836 	.db #0x00	; 0
   4AC4 00                 2837 	.db #0x00	; 0
   4AC5 00                 2838 	.db #0x00	; 0
   4AC6 00                 2839 	.db #0x00	; 0
   4AC7 00                 2840 	.db #0x00	; 0
   4AC8                    2841 _font_193:
   4AC8 00                 2842 	.db #0x00	; 0
   4AC9 00                 2843 	.db #0x00	; 0
   4ACA 55                 2844 	.db #0x55	; 85	'U'
   4ACB 00                 2845 	.db #0x00	; 0
   4ACC 55                 2846 	.db #0x55	; 85	'U'
   4ACD 00                 2847 	.db #0x00	; 0
   4ACE 55                 2848 	.db #0x55	; 85	'U'
   4ACF 00                 2849 	.db #0x00	; 0
   4AD0 00                 2850 	.db #0x00	; 0
   4AD1 00                 2851 	.db #0x00	; 0
   4AD2 55                 2852 	.db #0x55	; 85	'U'
   4AD3 00                 2853 	.db #0x00	; 0
   4AD4                    2854 _font_194:
   4AD4 00                 2855 	.db #0x00	; 0
   4AD5 00                 2856 	.db #0x00	; 0
   4AD6 AA                 2857 	.db #0xaa	; 170
   4AD7 AA                 2858 	.db #0xaa	; 170
   4AD8 00                 2859 	.db #0x00	; 0
   4AD9 00                 2860 	.db #0x00	; 0
   4ADA 00                 2861 	.db #0x00	; 0
   4ADB 00                 2862 	.db #0x00	; 0
   4ADC 00                 2863 	.db #0x00	; 0
   4ADD 00                 2864 	.db #0x00	; 0
   4ADE 00                 2865 	.db #0x00	; 0
   4ADF 00                 2866 	.db #0x00	; 0
   4AE0                    2867 _font_195:
   4AE0 00                 2868 	.db #0x00	; 0
   4AE1 00                 2869 	.db #0x00	; 0
   4AE2 AA                 2870 	.db #0xaa	; 170
   4AE3 AA                 2871 	.db #0xaa	; 170
   4AE4 FF                 2872 	.db #0xff	; 255
   4AE5 AA                 2873 	.db #0xaa	; 170
   4AE6 AA                 2874 	.db #0xaa	; 170
   4AE7 AA                 2875 	.db #0xaa	; 170
   4AE8 FF                 2876 	.db #0xff	; 255
   4AE9 AA                 2877 	.db #0xaa	; 170
   4AEA AA                 2878 	.db #0xaa	; 170
   4AEB AA                 2879 	.db #0xaa	; 170
   4AEC                    2880 _font_196:
   4AEC 00                 2881 	.db #0x00	; 0
   4AED 00                 2882 	.db #0x00	; 0
   4AEE 55                 2883 	.db #0x55	; 85	'U'
   4AEF AA                 2884 	.db #0xaa	; 170
   4AF0 FF                 2885 	.db #0xff	; 255
   4AF1 00                 2886 	.db #0x00	; 0
   4AF2 55                 2887 	.db #0x55	; 85	'U'
   4AF3 AA                 2888 	.db #0xaa	; 170
   4AF4 FF                 2889 	.db #0xff	; 255
   4AF5 00                 2890 	.db #0x00	; 0
   4AF6 55                 2891 	.db #0x55	; 85	'U'
   4AF7 00                 2892 	.db #0x00	; 0
   4AF8                    2893 _font_197:
   4AF8 00                 2894 	.db #0x00	; 0
   4AF9 00                 2895 	.db #0x00	; 0
   4AFA AA                 2896 	.db #0xaa	; 170
   4AFB AA                 2897 	.db #0xaa	; 170
   4AFC 00                 2898 	.db #0x00	; 0
   4AFD AA                 2899 	.db #0xaa	; 170
   4AFE 55                 2900 	.db #0x55	; 85	'U'
   4AFF 00                 2901 	.db #0x00	; 0
   4B00 AA                 2902 	.db #0xaa	; 170
   4B01 00                 2903 	.db #0x00	; 0
   4B02 AA                 2904 	.db #0xaa	; 170
   4B03 AA                 2905 	.db #0xaa	; 170
   4B04                    2906 _font_198:
   4B04 00                 2907 	.db #0x00	; 0
   4B05 00                 2908 	.db #0x00	; 0
   4B06 00                 2909 	.db #0x00	; 0
   4B07 AA                 2910 	.db #0xaa	; 170
   4B08 55                 2911 	.db #0x55	; 85	'U'
   4B09 55                 2912 	.db #0x55	; 85	'U'
   4B0A 00                 2913 	.db #0x00	; 0
   4B0B AA                 2914 	.db #0xaa	; 170
   4B0C 55                 2915 	.db #0x55	; 85	'U'
   4B0D 55                 2916 	.db #0x55	; 85	'U'
   4B0E 00                 2917 	.db #0x00	; 0
   4B0F FF                 2918 	.db #0xff	; 255
   4B10                    2919 _font_199:
   4B10 00                 2920 	.db #0x00	; 0
   4B11 00                 2921 	.db #0x00	; 0
   4B12 00                 2922 	.db #0x00	; 0
   4B13 AA                 2923 	.db #0xaa	; 170
   4B14 55                 2924 	.db #0x55	; 85	'U'
   4B15 00                 2925 	.db #0x00	; 0
   4B16 00                 2926 	.db #0x00	; 0
   4B17 00                 2927 	.db #0x00	; 0
   4B18 00                 2928 	.db #0x00	; 0
   4B19 00                 2929 	.db #0x00	; 0
   4B1A 00                 2930 	.db #0x00	; 0
   4B1B 00                 2931 	.db #0x00	; 0
   4B1C                    2932 _font_200:
   4B1C 00                 2933 	.db #0x00	; 0
   4B1D 00                 2934 	.db #0x00	; 0
   4B1E 00                 2935 	.db #0x00	; 0
   4B1F AA                 2936 	.db #0xaa	; 170
   4B20 55                 2937 	.db #0x55	; 85	'U'
   4B21 00                 2938 	.db #0x00	; 0
   4B22 55                 2939 	.db #0x55	; 85	'U'
   4B23 00                 2940 	.db #0x00	; 0
   4B24 55                 2941 	.db #0x55	; 85	'U'
   4B25 00                 2942 	.db #0x00	; 0
   4B26 00                 2943 	.db #0x00	; 0
   4B27 AA                 2944 	.db #0xaa	; 170
   4B28                    2945 _font_201:
   4B28 00                 2946 	.db #0x00	; 0
   4B29 00                 2947 	.db #0x00	; 0
   4B2A 55                 2948 	.db #0x55	; 85	'U'
   4B2B 00                 2949 	.db #0x00	; 0
   4B2C 00                 2950 	.db #0x00	; 0
   4B2D AA                 2951 	.db #0xaa	; 170
   4B2E 00                 2952 	.db #0x00	; 0
   4B2F AA                 2953 	.db #0xaa	; 170
   4B30 00                 2954 	.db #0x00	; 0
   4B31 AA                 2955 	.db #0xaa	; 170
   4B32 55                 2956 	.db #0x55	; 85	'U'
   4B33 00                 2957 	.db #0x00	; 0
   4B34                    2958 _font_202:
   4B34 00                 2959 	.db #0x00	; 0
   4B35 00                 2960 	.db #0x00	; 0
   4B36 AA                 2961 	.db #0xaa	; 170
   4B37 AA                 2962 	.db #0xaa	; 170
   4B38 55                 2963 	.db #0x55	; 85	'U'
   4B39 00                 2964 	.db #0x00	; 0
   4B3A FF                 2965 	.db #0xff	; 255
   4B3B AA                 2966 	.db #0xaa	; 170
   4B3C 55                 2967 	.db #0x55	; 85	'U'
   4B3D 00                 2968 	.db #0x00	; 0
   4B3E AA                 2969 	.db #0xaa	; 170
   4B3F AA                 2970 	.db #0xaa	; 170
   4B40                    2971 _font_203:
   4B40 00                 2972 	.db #0x00	; 0
   4B41 00                 2973 	.db #0x00	; 0
   4B42 00                 2974 	.db #0x00	; 0
   4B43 00                 2975 	.db #0x00	; 0
   4B44 55                 2976 	.db #0x55	; 85	'U'
   4B45 00                 2977 	.db #0x00	; 0
   4B46 FF                 2978 	.db #0xff	; 255
   4B47 AA                 2979 	.db #0xaa	; 170
   4B48 55                 2980 	.db #0x55	; 85	'U'
   4B49 00                 2981 	.db #0x00	; 0
   4B4A 00                 2982 	.db #0x00	; 0
   4B4B 00                 2983 	.db #0x00	; 0
   4B4C                    2984 _font_204:
   4B4C 00                 2985 	.db #0x00	; 0
   4B4D 00                 2986 	.db #0x00	; 0
   4B4E 00                 2987 	.db #0x00	; 0
   4B4F 00                 2988 	.db #0x00	; 0
   4B50 00                 2989 	.db #0x00	; 0
   4B51 00                 2990 	.db #0x00	; 0
   4B52 00                 2991 	.db #0x00	; 0
   4B53 00                 2992 	.db #0x00	; 0
   4B54 55                 2993 	.db #0x55	; 85	'U'
   4B55 00                 2994 	.db #0x00	; 0
   4B56 AA                 2995 	.db #0xaa	; 170
   4B57 00                 2996 	.db #0x00	; 0
   4B58                    2997 _font_205:
   4B58 00                 2998 	.db #0x00	; 0
   4B59 00                 2999 	.db #0x00	; 0
   4B5A 00                 3000 	.db #0x00	; 0
   4B5B 00                 3001 	.db #0x00	; 0
   4B5C 00                 3002 	.db #0x00	; 0
   4B5D 00                 3003 	.db #0x00	; 0
   4B5E FF                 3004 	.db #0xff	; 255
   4B5F AA                 3005 	.db #0xaa	; 170
   4B60 00                 3006 	.db #0x00	; 0
   4B61 00                 3007 	.db #0x00	; 0
   4B62 00                 3008 	.db #0x00	; 0
   4B63 00                 3009 	.db #0x00	; 0
   4B64                    3010 _font_206:
   4B64 00                 3011 	.db #0x00	; 0
   4B65 00                 3012 	.db #0x00	; 0
   4B66 00                 3013 	.db #0x00	; 0
   4B67 00                 3014 	.db #0x00	; 0
   4B68 00                 3015 	.db #0x00	; 0
   4B69 00                 3016 	.db #0x00	; 0
   4B6A 00                 3017 	.db #0x00	; 0
   4B6B 00                 3018 	.db #0x00	; 0
   4B6C 00                 3019 	.db #0x00	; 0
   4B6D 00                 3020 	.db #0x00	; 0
   4B6E 55                 3021 	.db #0x55	; 85	'U'
   4B6F 00                 3022 	.db #0x00	; 0
   4B70                    3023 _font_207:
   4B70 00                 3024 	.db #0x00	; 0
   4B71 00                 3025 	.db #0x00	; 0
   4B72 00                 3026 	.db #0x00	; 0
   4B73 AA                 3027 	.db #0xaa	; 170
   4B74 00                 3028 	.db #0x00	; 0
   4B75 AA                 3029 	.db #0xaa	; 170
   4B76 55                 3030 	.db #0x55	; 85	'U'
   4B77 00                 3031 	.db #0x00	; 0
   4B78 AA                 3032 	.db #0xaa	; 170
   4B79 00                 3033 	.db #0x00	; 0
   4B7A AA                 3034 	.db #0xaa	; 170
   4B7B 00                 3035 	.db #0x00	; 0
   4B7C                    3036 _font_208:
   4B7C 00                 3037 	.db #0x00	; 0
   4B7D 00                 3038 	.db #0x00	; 0
   4B7E FF                 3039 	.db #0xff	; 255
   4B7F AA                 3040 	.db #0xaa	; 170
   4B80 AA                 3041 	.db #0xaa	; 170
   4B81 AA                 3042 	.db #0xaa	; 170
   4B82 AA                 3043 	.db #0xaa	; 170
   4B83 AA                 3044 	.db #0xaa	; 170
   4B84 AA                 3045 	.db #0xaa	; 170
   4B85 AA                 3046 	.db #0xaa	; 170
   4B86 FF                 3047 	.db #0xff	; 255
   4B87 AA                 3048 	.db #0xaa	; 170
   4B88                    3049 _font_209:
   4B88 00                 3050 	.db #0x00	; 0
   4B89 00                 3051 	.db #0x00	; 0
   4B8A 55                 3052 	.db #0x55	; 85	'U'
   4B8B 00                 3053 	.db #0x00	; 0
   4B8C 55                 3054 	.db #0x55	; 85	'U'
   4B8D 00                 3055 	.db #0x00	; 0
   4B8E 55                 3056 	.db #0x55	; 85	'U'
   4B8F 00                 3057 	.db #0x00	; 0
   4B90 55                 3058 	.db #0x55	; 85	'U'
   4B91 00                 3059 	.db #0x00	; 0
   4B92 55                 3060 	.db #0x55	; 85	'U'
   4B93 00                 3061 	.db #0x00	; 0
   4B94                    3062 _font_210:
   4B94 00                 3063 	.db #0x00	; 0
   4B95 00                 3064 	.db #0x00	; 0
   4B96 FF                 3065 	.db #0xff	; 255
   4B97 AA                 3066 	.db #0xaa	; 170
   4B98 00                 3067 	.db #0x00	; 0
   4B99 AA                 3068 	.db #0xaa	; 170
   4B9A FF                 3069 	.db #0xff	; 255
   4B9B AA                 3070 	.db #0xaa	; 170
   4B9C AA                 3071 	.db #0xaa	; 170
   4B9D 00                 3072 	.db #0x00	; 0
   4B9E FF                 3073 	.db #0xff	; 255
   4B9F AA                 3074 	.db #0xaa	; 170
   4BA0                    3075 _font_211:
   4BA0 00                 3076 	.db #0x00	; 0
   4BA1 00                 3077 	.db #0x00	; 0
   4BA2 FF                 3078 	.db #0xff	; 255
   4BA3 AA                 3079 	.db #0xaa	; 170
   4BA4 00                 3080 	.db #0x00	; 0
   4BA5 AA                 3081 	.db #0xaa	; 170
   4BA6 55                 3082 	.db #0x55	; 85	'U'
   4BA7 AA                 3083 	.db #0xaa	; 170
   4BA8 00                 3084 	.db #0x00	; 0
   4BA9 AA                 3085 	.db #0xaa	; 170
   4BAA FF                 3086 	.db #0xff	; 255
   4BAB AA                 3087 	.db #0xaa	; 170
   4BAC                    3088 _font_212:
   4BAC 00                 3089 	.db #0x00	; 0
   4BAD 00                 3090 	.db #0x00	; 0
   4BAE AA                 3091 	.db #0xaa	; 170
   4BAF AA                 3092 	.db #0xaa	; 170
   4BB0 AA                 3093 	.db #0xaa	; 170
   4BB1 AA                 3094 	.db #0xaa	; 170
   4BB2 FF                 3095 	.db #0xff	; 255
   4BB3 AA                 3096 	.db #0xaa	; 170
   4BB4 00                 3097 	.db #0x00	; 0
   4BB5 AA                 3098 	.db #0xaa	; 170
   4BB6 00                 3099 	.db #0x00	; 0
   4BB7 AA                 3100 	.db #0xaa	; 170
   4BB8                    3101 _font_213:
   4BB8 00                 3102 	.db #0x00	; 0
   4BB9 00                 3103 	.db #0x00	; 0
   4BBA FF                 3104 	.db #0xff	; 255
   4BBB AA                 3105 	.db #0xaa	; 170
   4BBC AA                 3106 	.db #0xaa	; 170
   4BBD 00                 3107 	.db #0x00	; 0
   4BBE FF                 3108 	.db #0xff	; 255
   4BBF AA                 3109 	.db #0xaa	; 170
   4BC0 00                 3110 	.db #0x00	; 0
   4BC1 AA                 3111 	.db #0xaa	; 170
   4BC2 FF                 3112 	.db #0xff	; 255
   4BC3 AA                 3113 	.db #0xaa	; 170
   4BC4                    3114 _font_214:
   4BC4 00                 3115 	.db #0x00	; 0
   4BC5 00                 3116 	.db #0x00	; 0
   4BC6 FF                 3117 	.db #0xff	; 255
   4BC7 AA                 3118 	.db #0xaa	; 170
   4BC8 AA                 3119 	.db #0xaa	; 170
   4BC9 00                 3120 	.db #0x00	; 0
   4BCA FF                 3121 	.db #0xff	; 255
   4BCB AA                 3122 	.db #0xaa	; 170
   4BCC AA                 3123 	.db #0xaa	; 170
   4BCD AA                 3124 	.db #0xaa	; 170
   4BCE FF                 3125 	.db #0xff	; 255
   4BCF AA                 3126 	.db #0xaa	; 170
   4BD0                    3127 _font_215:
   4BD0 00                 3128 	.db #0x00	; 0
   4BD1 00                 3129 	.db #0x00	; 0
   4BD2 FF                 3130 	.db #0xff	; 255
   4BD3 AA                 3131 	.db #0xaa	; 170
   4BD4 00                 3132 	.db #0x00	; 0
   4BD5 AA                 3133 	.db #0xaa	; 170
   4BD6 00                 3134 	.db #0x00	; 0
   4BD7 AA                 3135 	.db #0xaa	; 170
   4BD8 00                 3136 	.db #0x00	; 0
   4BD9 AA                 3137 	.db #0xaa	; 170
   4BDA 00                 3138 	.db #0x00	; 0
   4BDB AA                 3139 	.db #0xaa	; 170
   4BDC                    3140 _font_216:
   4BDC 00                 3141 	.db #0x00	; 0
   4BDD 00                 3142 	.db #0x00	; 0
   4BDE FF                 3143 	.db #0xff	; 255
   4BDF AA                 3144 	.db #0xaa	; 170
   4BE0 AA                 3145 	.db #0xaa	; 170
   4BE1 AA                 3146 	.db #0xaa	; 170
   4BE2 FF                 3147 	.db #0xff	; 255
   4BE3 AA                 3148 	.db #0xaa	; 170
   4BE4 AA                 3149 	.db #0xaa	; 170
   4BE5 AA                 3150 	.db #0xaa	; 170
   4BE6 FF                 3151 	.db #0xff	; 255
   4BE7 AA                 3152 	.db #0xaa	; 170
   4BE8                    3153 _font_217:
   4BE8 00                 3154 	.db #0x00	; 0
   4BE9 00                 3155 	.db #0x00	; 0
   4BEA FF                 3156 	.db #0xff	; 255
   4BEB AA                 3157 	.db #0xaa	; 170
   4BEC AA                 3158 	.db #0xaa	; 170
   4BED AA                 3159 	.db #0xaa	; 170
   4BEE FF                 3160 	.db #0xff	; 255
   4BEF AA                 3161 	.db #0xaa	; 170
   4BF0 00                 3162 	.db #0x00	; 0
   4BF1 AA                 3163 	.db #0xaa	; 170
   4BF2 FF                 3164 	.db #0xff	; 255
   4BF3 AA                 3165 	.db #0xaa	; 170
   4BF4                    3166 _font_218:
   4BF4 00                 3167 	.db #0x00	; 0
   4BF5 00                 3168 	.db #0x00	; 0
   4BF6 00                 3169 	.db #0x00	; 0
   4BF7 00                 3170 	.db #0x00	; 0
   4BF8 55                 3171 	.db #0x55	; 85	'U'
   4BF9 00                 3172 	.db #0x00	; 0
   4BFA 00                 3173 	.db #0x00	; 0
   4BFB 00                 3174 	.db #0x00	; 0
   4BFC 55                 3175 	.db #0x55	; 85	'U'
   4BFD 00                 3176 	.db #0x00	; 0
   4BFE 00                 3177 	.db #0x00	; 0
   4BFF 00                 3178 	.db #0x00	; 0
   4C00                    3179 _font_219:
   4C00 00                 3180 	.db #0x00	; 0
   4C01 00                 3181 	.db #0x00	; 0
   4C02 00                 3182 	.db #0x00	; 0
   4C03 00                 3183 	.db #0x00	; 0
   4C04 55                 3184 	.db #0x55	; 85	'U'
   4C05 00                 3185 	.db #0x00	; 0
   4C06 00                 3186 	.db #0x00	; 0
   4C07 00                 3187 	.db #0x00	; 0
   4C08 55                 3188 	.db #0x55	; 85	'U'
   4C09 00                 3189 	.db #0x00	; 0
   4C0A AA                 3190 	.db #0xaa	; 170
   4C0B 00                 3191 	.db #0x00	; 0
   4C0C                    3192 _font_220:
   4C0C 00                 3193 	.db #0x00	; 0
   4C0D 00                 3194 	.db #0x00	; 0
   4C0E 00                 3195 	.db #0x00	; 0
   4C0F AA                 3196 	.db #0xaa	; 170
   4C10 55                 3197 	.db #0x55	; 85	'U'
   4C11 00                 3198 	.db #0x00	; 0
   4C12 AA                 3199 	.db #0xaa	; 170
   4C13 00                 3200 	.db #0x00	; 0
   4C14 55                 3201 	.db #0x55	; 85	'U'
   4C15 00                 3202 	.db #0x00	; 0
   4C16 00                 3203 	.db #0x00	; 0
   4C17 AA                 3204 	.db #0xaa	; 170
   4C18                    3205 _font_221:
   4C18 00                 3206 	.db #0x00	; 0
   4C19 00                 3207 	.db #0x00	; 0
   4C1A 00                 3208 	.db #0x00	; 0
   4C1B 00                 3209 	.db #0x00	; 0
   4C1C FF                 3210 	.db #0xff	; 255
   4C1D AA                 3211 	.db #0xaa	; 170
   4C1E 00                 3212 	.db #0x00	; 0
   4C1F 00                 3213 	.db #0x00	; 0
   4C20 FF                 3214 	.db #0xff	; 255
   4C21 AA                 3215 	.db #0xaa	; 170
   4C22 00                 3216 	.db #0x00	; 0
   4C23 00                 3217 	.db #0x00	; 0
   4C24                    3218 _font_222:
   4C24 00                 3219 	.db #0x00	; 0
   4C25 00                 3220 	.db #0x00	; 0
   4C26 AA                 3221 	.db #0xaa	; 170
   4C27 00                 3222 	.db #0x00	; 0
   4C28 55                 3223 	.db #0x55	; 85	'U'
   4C29 00                 3224 	.db #0x00	; 0
   4C2A 00                 3225 	.db #0x00	; 0
   4C2B AA                 3226 	.db #0xaa	; 170
   4C2C 55                 3227 	.db #0x55	; 85	'U'
   4C2D 00                 3228 	.db #0x00	; 0
   4C2E AA                 3229 	.db #0xaa	; 170
   4C2F 00                 3230 	.db #0x00	; 0
   4C30                    3231 _font_223:
   4C30 00                 3232 	.db #0x00	; 0
   4C31 00                 3233 	.db #0x00	; 0
   4C32 55                 3234 	.db #0x55	; 85	'U'
   4C33 AA                 3235 	.db #0xaa	; 170
   4C34 00                 3236 	.db #0x00	; 0
   4C35 AA                 3237 	.db #0xaa	; 170
   4C36 55                 3238 	.db #0x55	; 85	'U'
   4C37 00                 3239 	.db #0x00	; 0
   4C38 00                 3240 	.db #0x00	; 0
   4C39 00                 3241 	.db #0x00	; 0
   4C3A 55                 3242 	.db #0x55	; 85	'U'
   4C3B 00                 3243 	.db #0x00	; 0
   4C3C                    3244 _font_224:
   4C3C 00                 3245 	.db #0x00	; 0
   4C3D 00                 3246 	.db #0x00	; 0
   4C3E 55                 3247 	.db #0x55	; 85	'U'
   4C3F 00                 3248 	.db #0x00	; 0
   4C40 AA                 3249 	.db #0xaa	; 170
   4C41 AA                 3250 	.db #0xaa	; 170
   4C42 FF                 3251 	.db #0xff	; 255
   4C43 AA                 3252 	.db #0xaa	; 170
   4C44 AA                 3253 	.db #0xaa	; 170
   4C45 00                 3254 	.db #0x00	; 0
   4C46 55                 3255 	.db #0x55	; 85	'U'
   4C47 AA                 3256 	.db #0xaa	; 170
   4C48                    3257 _font_225:
   4C48 00                 3258 	.db #0x00	; 0
   4C49 00                 3259 	.db #0x00	; 0
   4C4A FF                 3260 	.db #0xff	; 255
   4C4B AA                 3261 	.db #0xaa	; 170
   4C4C AA                 3262 	.db #0xaa	; 170
   4C4D AA                 3263 	.db #0xaa	; 170
   4C4E FF                 3264 	.db #0xff	; 255
   4C4F AA                 3265 	.db #0xaa	; 170
   4C50 AA                 3266 	.db #0xaa	; 170
   4C51 AA                 3267 	.db #0xaa	; 170
   4C52 AA                 3268 	.db #0xaa	; 170
   4C53 AA                 3269 	.db #0xaa	; 170
   4C54                    3270 _font_226:
   4C54 00                 3271 	.db #0x00	; 0
   4C55 00                 3272 	.db #0x00	; 0
   4C56 FF                 3273 	.db #0xff	; 255
   4C57 00                 3274 	.db #0x00	; 0
   4C58 AA                 3275 	.db #0xaa	; 170
   4C59 AA                 3276 	.db #0xaa	; 170
   4C5A FF                 3277 	.db #0xff	; 255
   4C5B 00                 3278 	.db #0x00	; 0
   4C5C AA                 3279 	.db #0xaa	; 170
   4C5D AA                 3280 	.db #0xaa	; 170
   4C5E FF                 3281 	.db #0xff	; 255
   4C5F 00                 3282 	.db #0x00	; 0
   4C60                    3283 _font_227:
   4C60 00                 3284 	.db #0x00	; 0
   4C61 00                 3285 	.db #0x00	; 0
   4C62 FF                 3286 	.db #0xff	; 255
   4C63 AA                 3287 	.db #0xaa	; 170
   4C64 AA                 3288 	.db #0xaa	; 170
   4C65 00                 3289 	.db #0x00	; 0
   4C66 AA                 3290 	.db #0xaa	; 170
   4C67 00                 3291 	.db #0x00	; 0
   4C68 AA                 3292 	.db #0xaa	; 170
   4C69 00                 3293 	.db #0x00	; 0
   4C6A FF                 3294 	.db #0xff	; 255
   4C6B AA                 3295 	.db #0xaa	; 170
   4C6C                    3296 _font_228:
   4C6C 00                 3297 	.db #0x00	; 0
   4C6D 00                 3298 	.db #0x00	; 0
   4C6E FF                 3299 	.db #0xff	; 255
   4C6F 00                 3300 	.db #0x00	; 0
   4C70 AA                 3301 	.db #0xaa	; 170
   4C71 AA                 3302 	.db #0xaa	; 170
   4C72 AA                 3303 	.db #0xaa	; 170
   4C73 AA                 3304 	.db #0xaa	; 170
   4C74 AA                 3305 	.db #0xaa	; 170
   4C75 AA                 3306 	.db #0xaa	; 170
   4C76 FF                 3307 	.db #0xff	; 255
   4C77 00                 3308 	.db #0x00	; 0
   4C78                    3309 _font_229:
   4C78 00                 3310 	.db #0x00	; 0
   4C79 00                 3311 	.db #0x00	; 0
   4C7A FF                 3312 	.db #0xff	; 255
   4C7B AA                 3313 	.db #0xaa	; 170
   4C7C AA                 3314 	.db #0xaa	; 170
   4C7D 00                 3315 	.db #0x00	; 0
   4C7E FF                 3316 	.db #0xff	; 255
   4C7F 00                 3317 	.db #0x00	; 0
   4C80 AA                 3318 	.db #0xaa	; 170
   4C81 00                 3319 	.db #0x00	; 0
   4C82 FF                 3320 	.db #0xff	; 255
   4C83 AA                 3321 	.db #0xaa	; 170
   4C84                    3322 _font_230:
   4C84 00                 3323 	.db #0x00	; 0
   4C85 00                 3324 	.db #0x00	; 0
   4C86 FF                 3325 	.db #0xff	; 255
   4C87 AA                 3326 	.db #0xaa	; 170
   4C88 AA                 3327 	.db #0xaa	; 170
   4C89 00                 3328 	.db #0x00	; 0
   4C8A FF                 3329 	.db #0xff	; 255
   4C8B 00                 3330 	.db #0x00	; 0
   4C8C AA                 3331 	.db #0xaa	; 170
   4C8D 00                 3332 	.db #0x00	; 0
   4C8E AA                 3333 	.db #0xaa	; 170
   4C8F 00                 3334 	.db #0x00	; 0
   4C90                    3335 _font_231:
   4C90 00                 3336 	.db #0x00	; 0
   4C91 00                 3337 	.db #0x00	; 0
   4C92 FF                 3338 	.db #0xff	; 255
   4C93 AA                 3339 	.db #0xaa	; 170
   4C94 AA                 3340 	.db #0xaa	; 170
   4C95 00                 3341 	.db #0x00	; 0
   4C96 AA                 3342 	.db #0xaa	; 170
   4C97 00                 3343 	.db #0x00	; 0
   4C98 AA                 3344 	.db #0xaa	; 170
   4C99 AA                 3345 	.db #0xaa	; 170
   4C9A FF                 3346 	.db #0xff	; 255
   4C9B AA                 3347 	.db #0xaa	; 170
   4C9C                    3348 _font_232:
   4C9C 00                 3349 	.db #0x00	; 0
   4C9D 00                 3350 	.db #0x00	; 0
   4C9E AA                 3351 	.db #0xaa	; 170
   4C9F AA                 3352 	.db #0xaa	; 170
   4CA0 AA                 3353 	.db #0xaa	; 170
   4CA1 AA                 3354 	.db #0xaa	; 170
   4CA2 FF                 3355 	.db #0xff	; 255
   4CA3 AA                 3356 	.db #0xaa	; 170
   4CA4 AA                 3357 	.db #0xaa	; 170
   4CA5 AA                 3358 	.db #0xaa	; 170
   4CA6 AA                 3359 	.db #0xaa	; 170
   4CA7 AA                 3360 	.db #0xaa	; 170
   4CA8                    3361 _font_233:
   4CA8 00                 3362 	.db #0x00	; 0
   4CA9 00                 3363 	.db #0x00	; 0
   4CAA FF                 3364 	.db #0xff	; 255
   4CAB AA                 3365 	.db #0xaa	; 170
   4CAC 55                 3366 	.db #0x55	; 85	'U'
   4CAD 00                 3367 	.db #0x00	; 0
   4CAE 55                 3368 	.db #0x55	; 85	'U'
   4CAF 00                 3369 	.db #0x00	; 0
   4CB0 55                 3370 	.db #0x55	; 85	'U'
   4CB1 00                 3371 	.db #0x00	; 0
   4CB2 FF                 3372 	.db #0xff	; 255
   4CB3 AA                 3373 	.db #0xaa	; 170
   4CB4                    3374 _font_234:
   4CB4 00                 3375 	.db #0x00	; 0
   4CB5 00                 3376 	.db #0x00	; 0
   4CB6 FF                 3377 	.db #0xff	; 255
   4CB7 AA                 3378 	.db #0xaa	; 170
   4CB8 55                 3379 	.db #0x55	; 85	'U'
   4CB9 00                 3380 	.db #0x00	; 0
   4CBA 55                 3381 	.db #0x55	; 85	'U'
   4CBB 00                 3382 	.db #0x00	; 0
   4CBC 55                 3383 	.db #0x55	; 85	'U'
   4CBD 00                 3384 	.db #0x00	; 0
   4CBE FF                 3385 	.db #0xff	; 255
   4CBF 00                 3386 	.db #0x00	; 0
   4CC0                    3387 _font_235:
   4CC0 00                 3388 	.db #0x00	; 0
   4CC1 00                 3389 	.db #0x00	; 0
   4CC2 AA                 3390 	.db #0xaa	; 170
   4CC3 AA                 3391 	.db #0xaa	; 170
   4CC4 AA                 3392 	.db #0xaa	; 170
   4CC5 AA                 3393 	.db #0xaa	; 170
   4CC6 FF                 3394 	.db #0xff	; 255
   4CC7 00                 3395 	.db #0x00	; 0
   4CC8 AA                 3396 	.db #0xaa	; 170
   4CC9 AA                 3397 	.db #0xaa	; 170
   4CCA AA                 3398 	.db #0xaa	; 170
   4CCB AA                 3399 	.db #0xaa	; 170
   4CCC                    3400 _font_236:
   4CCC 00                 3401 	.db #0x00	; 0
   4CCD 00                 3402 	.db #0x00	; 0
   4CCE AA                 3403 	.db #0xaa	; 170
   4CCF 00                 3404 	.db #0x00	; 0
   4CD0 AA                 3405 	.db #0xaa	; 170
   4CD1 00                 3406 	.db #0x00	; 0
   4CD2 AA                 3407 	.db #0xaa	; 170
   4CD3 00                 3408 	.db #0x00	; 0
   4CD4 AA                 3409 	.db #0xaa	; 170
   4CD5 00                 3410 	.db #0x00	; 0
   4CD6 FF                 3411 	.db #0xff	; 255
   4CD7 AA                 3412 	.db #0xaa	; 170
   4CD8                    3413 _font_237:
   4CD8 00                 3414 	.db #0x00	; 0
   4CD9 00                 3415 	.db #0x00	; 0
   4CDA AA                 3416 	.db #0xaa	; 170
   4CDB AA                 3417 	.db #0xaa	; 170
   4CDC FF                 3418 	.db #0xff	; 255
   4CDD AA                 3419 	.db #0xaa	; 170
   4CDE AA                 3420 	.db #0xaa	; 170
   4CDF AA                 3421 	.db #0xaa	; 170
   4CE0 AA                 3422 	.db #0xaa	; 170
   4CE1 AA                 3423 	.db #0xaa	; 170
   4CE2 AA                 3424 	.db #0xaa	; 170
   4CE3 AA                 3425 	.db #0xaa	; 170
   4CE4                    3426 _font_238:
   4CE4 00                 3427 	.db #0x00	; 0
   4CE5 00                 3428 	.db #0x00	; 0
   4CE6 FF                 3429 	.db #0xff	; 255
   4CE7 AA                 3430 	.db #0xaa	; 170
   4CE8 AA                 3431 	.db #0xaa	; 170
   4CE9 AA                 3432 	.db #0xaa	; 170
   4CEA AA                 3433 	.db #0xaa	; 170
   4CEB AA                 3434 	.db #0xaa	; 170
   4CEC AA                 3435 	.db #0xaa	; 170
   4CED AA                 3436 	.db #0xaa	; 170
   4CEE AA                 3437 	.db #0xaa	; 170
   4CEF AA                 3438 	.db #0xaa	; 170
   4CF0                    3439 _font_239:
   4CF0 00                 3440 	.db #0x00	; 0
   4CF1 00                 3441 	.db #0x00	; 0
   4CF2 FF                 3442 	.db #0xff	; 255
   4CF3 AA                 3443 	.db #0xaa	; 170
   4CF4 AA                 3444 	.db #0xaa	; 170
   4CF5 AA                 3445 	.db #0xaa	; 170
   4CF6 AA                 3446 	.db #0xaa	; 170
   4CF7 AA                 3447 	.db #0xaa	; 170
   4CF8 AA                 3448 	.db #0xaa	; 170
   4CF9 AA                 3449 	.db #0xaa	; 170
   4CFA FF                 3450 	.db #0xff	; 255
   4CFB AA                 3451 	.db #0xaa	; 170
   4CFC                    3452 _font_240:
   4CFC 00                 3453 	.db #0x00	; 0
   4CFD 00                 3454 	.db #0x00	; 0
   4CFE FF                 3455 	.db #0xff	; 255
   4CFF AA                 3456 	.db #0xaa	; 170
   4D00 AA                 3457 	.db #0xaa	; 170
   4D01 AA                 3458 	.db #0xaa	; 170
   4D02 FF                 3459 	.db #0xff	; 255
   4D03 AA                 3460 	.db #0xaa	; 170
   4D04 AA                 3461 	.db #0xaa	; 170
   4D05 00                 3462 	.db #0x00	; 0
   4D06 AA                 3463 	.db #0xaa	; 170
   4D07 00                 3464 	.db #0x00	; 0
   4D08                    3465 _font_241:
   4D08 00                 3466 	.db #0x00	; 0
   4D09 00                 3467 	.db #0x00	; 0
   4D0A FF                 3468 	.db #0xff	; 255
   4D0B AA                 3469 	.db #0xaa	; 170
   4D0C AA                 3470 	.db #0xaa	; 170
   4D0D AA                 3471 	.db #0xaa	; 170
   4D0E AA                 3472 	.db #0xaa	; 170
   4D0F AA                 3473 	.db #0xaa	; 170
   4D10 AA                 3474 	.db #0xaa	; 170
   4D11 AA                 3475 	.db #0xaa	; 170
   4D12 FF                 3476 	.db #0xff	; 255
   4D13 00                 3477 	.db #0x00	; 0
   4D14                    3478 _font_242:
   4D14 00                 3479 	.db #0x00	; 0
   4D15 00                 3480 	.db #0x00	; 0
   4D16 FF                 3481 	.db #0xff	; 255
   4D17 AA                 3482 	.db #0xaa	; 170
   4D18 AA                 3483 	.db #0xaa	; 170
   4D19 AA                 3484 	.db #0xaa	; 170
   4D1A FF                 3485 	.db #0xff	; 255
   4D1B 00                 3486 	.db #0x00	; 0
   4D1C AA                 3487 	.db #0xaa	; 170
   4D1D AA                 3488 	.db #0xaa	; 170
   4D1E AA                 3489 	.db #0xaa	; 170
   4D1F AA                 3490 	.db #0xaa	; 170
   4D20                    3491 _font_243:
   4D20 00                 3492 	.db #0x00	; 0
   4D21 00                 3493 	.db #0x00	; 0
   4D22 55                 3494 	.db #0x55	; 85	'U'
   4D23 AA                 3495 	.db #0xaa	; 170
   4D24 AA                 3496 	.db #0xaa	; 170
   4D25 00                 3497 	.db #0x00	; 0
   4D26 55                 3498 	.db #0x55	; 85	'U'
   4D27 00                 3499 	.db #0x00	; 0
   4D28 00                 3500 	.db #0x00	; 0
   4D29 AA                 3501 	.db #0xaa	; 170
   4D2A FF                 3502 	.db #0xff	; 255
   4D2B 00                 3503 	.db #0x00	; 0
   4D2C                    3504 _font_244:
   4D2C 00                 3505 	.db #0x00	; 0
   4D2D 00                 3506 	.db #0x00	; 0
   4D2E FF                 3507 	.db #0xff	; 255
   4D2F AA                 3508 	.db #0xaa	; 170
   4D30 55                 3509 	.db #0x55	; 85	'U'
   4D31 00                 3510 	.db #0x00	; 0
   4D32 55                 3511 	.db #0x55	; 85	'U'
   4D33 00                 3512 	.db #0x00	; 0
   4D34 55                 3513 	.db #0x55	; 85	'U'
   4D35 00                 3514 	.db #0x00	; 0
   4D36 55                 3515 	.db #0x55	; 85	'U'
   4D37 00                 3516 	.db #0x00	; 0
   4D38                    3517 _font_245:
   4D38 00                 3518 	.db #0x00	; 0
   4D39 00                 3519 	.db #0x00	; 0
   4D3A AA                 3520 	.db #0xaa	; 170
   4D3B AA                 3521 	.db #0xaa	; 170
   4D3C AA                 3522 	.db #0xaa	; 170
   4D3D AA                 3523 	.db #0xaa	; 170
   4D3E AA                 3524 	.db #0xaa	; 170
   4D3F AA                 3525 	.db #0xaa	; 170
   4D40 AA                 3526 	.db #0xaa	; 170
   4D41 AA                 3527 	.db #0xaa	; 170
   4D42 FF                 3528 	.db #0xff	; 255
   4D43 AA                 3529 	.db #0xaa	; 170
   4D44                    3530 _font_246:
   4D44 00                 3531 	.db #0x00	; 0
   4D45 00                 3532 	.db #0x00	; 0
   4D46 AA                 3533 	.db #0xaa	; 170
   4D47 AA                 3534 	.db #0xaa	; 170
   4D48 AA                 3535 	.db #0xaa	; 170
   4D49 AA                 3536 	.db #0xaa	; 170
   4D4A AA                 3537 	.db #0xaa	; 170
   4D4B AA                 3538 	.db #0xaa	; 170
   4D4C 55                 3539 	.db #0x55	; 85	'U'
   4D4D 00                 3540 	.db #0x00	; 0
   4D4E 55                 3541 	.db #0x55	; 85	'U'
   4D4F 00                 3542 	.db #0x00	; 0
   4D50                    3543 _font_247:
   4D50 00                 3544 	.db #0x00	; 0
   4D51 00                 3545 	.db #0x00	; 0
   4D52 AA                 3546 	.db #0xaa	; 170
   4D53 AA                 3547 	.db #0xaa	; 170
   4D54 AA                 3548 	.db #0xaa	; 170
   4D55 AA                 3549 	.db #0xaa	; 170
   4D56 AA                 3550 	.db #0xaa	; 170
   4D57 AA                 3551 	.db #0xaa	; 170
   4D58 FF                 3552 	.db #0xff	; 255
   4D59 AA                 3553 	.db #0xaa	; 170
   4D5A AA                 3554 	.db #0xaa	; 170
   4D5B AA                 3555 	.db #0xaa	; 170
   4D5C                    3556 _font_248:
   4D5C 00                 3557 	.db #0x00	; 0
   4D5D 00                 3558 	.db #0x00	; 0
   4D5E AA                 3559 	.db #0xaa	; 170
   4D5F AA                 3560 	.db #0xaa	; 170
   4D60 AA                 3561 	.db #0xaa	; 170
   4D61 AA                 3562 	.db #0xaa	; 170
   4D62 55                 3563 	.db #0x55	; 85	'U'
   4D63 00                 3564 	.db #0x00	; 0
   4D64 AA                 3565 	.db #0xaa	; 170
   4D65 AA                 3566 	.db #0xaa	; 170
   4D66 AA                 3567 	.db #0xaa	; 170
   4D67 AA                 3568 	.db #0xaa	; 170
   4D68                    3569 _font_249:
   4D68 00                 3570 	.db #0x00	; 0
   4D69 00                 3571 	.db #0x00	; 0
   4D6A AA                 3572 	.db #0xaa	; 170
   4D6B AA                 3573 	.db #0xaa	; 170
   4D6C AA                 3574 	.db #0xaa	; 170
   4D6D AA                 3575 	.db #0xaa	; 170
   4D6E FF                 3576 	.db #0xff	; 255
   4D6F AA                 3577 	.db #0xaa	; 170
   4D70 55                 3578 	.db #0x55	; 85	'U'
   4D71 00                 3579 	.db #0x00	; 0
   4D72 55                 3580 	.db #0x55	; 85	'U'
   4D73 00                 3581 	.db #0x00	; 0
   4D74                    3582 _font_250:
   4D74 00                 3583 	.db #0x00	; 0
   4D75 00                 3584 	.db #0x00	; 0
   4D76 FF                 3585 	.db #0xff	; 255
   4D77 AA                 3586 	.db #0xaa	; 170
   4D78 00                 3587 	.db #0x00	; 0
   4D79 AA                 3588 	.db #0xaa	; 170
   4D7A 55                 3589 	.db #0x55	; 85	'U'
   4D7B 00                 3590 	.db #0x00	; 0
   4D7C AA                 3591 	.db #0xaa	; 170
   4D7D 00                 3592 	.db #0x00	; 0
   4D7E FF                 3593 	.db #0xff	; 255
   4D7F AA                 3594 	.db #0xaa	; 170
   4D80                    3595 _font_251:
   4D80 00                 3596 	.db #0x00	; 0
   4D81 00                 3597 	.db #0x00	; 0
   4D82 55                 3598 	.db #0x55	; 85	'U'
   4D83 AA                 3599 	.db #0xaa	; 170
   4D84 55                 3600 	.db #0x55	; 85	'U'
   4D85 00                 3601 	.db #0x00	; 0
   4D86 55                 3602 	.db #0x55	; 85	'U'
   4D87 00                 3603 	.db #0x00	; 0
   4D88 55                 3604 	.db #0x55	; 85	'U'
   4D89 00                 3605 	.db #0x00	; 0
   4D8A 55                 3606 	.db #0x55	; 85	'U'
   4D8B AA                 3607 	.db #0xaa	; 170
   4D8C                    3608 _font_252:
   4D8C 00                 3609 	.db #0x00	; 0
   4D8D 00                 3610 	.db #0x00	; 0
   4D8E AA                 3611 	.db #0xaa	; 170
   4D8F 00                 3612 	.db #0x00	; 0
   4D90 AA                 3613 	.db #0xaa	; 170
   4D91 00                 3614 	.db #0x00	; 0
   4D92 55                 3615 	.db #0x55	; 85	'U'
   4D93 00                 3616 	.db #0x00	; 0
   4D94 00                 3617 	.db #0x00	; 0
   4D95 AA                 3618 	.db #0xaa	; 170
   4D96 00                 3619 	.db #0x00	; 0
   4D97 AA                 3620 	.db #0xaa	; 170
   4D98                    3621 _font_253:
   4D98 00                 3622 	.db #0x00	; 0
   4D99 00                 3623 	.db #0x00	; 0
   4D9A 55                 3624 	.db #0x55	; 85	'U'
   4D9B AA                 3625 	.db #0xaa	; 170
   4D9C 00                 3626 	.db #0x00	; 0
   4D9D AA                 3627 	.db #0xaa	; 170
   4D9E 00                 3628 	.db #0x00	; 0
   4D9F AA                 3629 	.db #0xaa	; 170
   4DA0 00                 3630 	.db #0x00	; 0
   4DA1 AA                 3631 	.db #0xaa	; 170
   4DA2 55                 3632 	.db #0x55	; 85	'U'
   4DA3 AA                 3633 	.db #0xaa	; 170
   4DA4                    3634 _font_254:
   4DA4 00                 3635 	.db #0x00	; 0
   4DA5 00                 3636 	.db #0x00	; 0
   4DA6 55                 3637 	.db #0x55	; 85	'U'
   4DA7 00                 3638 	.db #0x00	; 0
   4DA8 AA                 3639 	.db #0xaa	; 170
   4DA9 AA                 3640 	.db #0xaa	; 170
   4DAA 00                 3641 	.db #0x00	; 0
   4DAB 00                 3642 	.db #0x00	; 0
   4DAC 00                 3643 	.db #0x00	; 0
   4DAD 00                 3644 	.db #0x00	; 0
   4DAE 00                 3645 	.db #0x00	; 0
   4DAF 00                 3646 	.db #0x00	; 0
   4DB0                    3647 _font_255:
   4DB0 00                 3648 	.db #0x00	; 0
   4DB1 00                 3649 	.db #0x00	; 0
   4DB2 00                 3650 	.db #0x00	; 0
   4DB3 00                 3651 	.db #0x00	; 0
   4DB4 00                 3652 	.db #0x00	; 0
   4DB5 00                 3653 	.db #0x00	; 0
   4DB6 00                 3654 	.db #0x00	; 0
   4DB7 00                 3655 	.db #0x00	; 0
   4DB8 00                 3656 	.db #0x00	; 0
   4DB9 00                 3657 	.db #0x00	; 0
   4DBA FF                 3658 	.db #0xff	; 255
   4DBB AA                 3659 	.db #0xaa	; 170
   4DBC                    3660 _font_256:
   4DBC 00                 3661 	.db #0x00	; 0
   4DBD 00                 3662 	.db #0x00	; 0
   4DBE 55                 3663 	.db #0x55	; 85	'U'
   4DBF 00                 3664 	.db #0x00	; 0
   4DC0 00                 3665 	.db #0x00	; 0
   4DC1 AA                 3666 	.db #0xaa	; 170
   4DC2 00                 3667 	.db #0x00	; 0
   4DC3 00                 3668 	.db #0x00	; 0
   4DC4 00                 3669 	.db #0x00	; 0
   4DC5 00                 3670 	.db #0x00	; 0
   4DC6 00                 3671 	.db #0x00	; 0
   4DC7 00                 3672 	.db #0x00	; 0
   4DC8                    3673 _font_257:
   4DC8 00                 3674 	.db #0x00	; 0
   4DC9 00                 3675 	.db #0x00	; 0
   4DCA FF                 3676 	.db #0xff	; 255
   4DCB AA                 3677 	.db #0xaa	; 170
   4DCC AA                 3678 	.db #0xaa	; 170
   4DCD AA                 3679 	.db #0xaa	; 170
   4DCE FF                 3680 	.db #0xff	; 255
   4DCF AA                 3681 	.db #0xaa	; 170
   4DD0 AA                 3682 	.db #0xaa	; 170
   4DD1 AA                 3683 	.db #0xaa	; 170
   4DD2 AA                 3684 	.db #0xaa	; 170
   4DD3 AA                 3685 	.db #0xaa	; 170
   4DD4                    3686 _font_258:
   4DD4 00                 3687 	.db #0x00	; 0
   4DD5 00                 3688 	.db #0x00	; 0
   4DD6 FF                 3689 	.db #0xff	; 255
   4DD7 00                 3690 	.db #0x00	; 0
   4DD8 AA                 3691 	.db #0xaa	; 170
   4DD9 AA                 3692 	.db #0xaa	; 170
   4DDA FF                 3693 	.db #0xff	; 255
   4DDB 00                 3694 	.db #0x00	; 0
   4DDC AA                 3695 	.db #0xaa	; 170
   4DDD AA                 3696 	.db #0xaa	; 170
   4DDE FF                 3697 	.db #0xff	; 255
   4DDF 00                 3698 	.db #0x00	; 0
   4DE0                    3699 _font_259:
   4DE0 00                 3700 	.db #0x00	; 0
   4DE1 00                 3701 	.db #0x00	; 0
   4DE2 FF                 3702 	.db #0xff	; 255
   4DE3 AA                 3703 	.db #0xaa	; 170
   4DE4 AA                 3704 	.db #0xaa	; 170
   4DE5 00                 3705 	.db #0x00	; 0
   4DE6 AA                 3706 	.db #0xaa	; 170
   4DE7 00                 3707 	.db #0x00	; 0
   4DE8 AA                 3708 	.db #0xaa	; 170
   4DE9 00                 3709 	.db #0x00	; 0
   4DEA FF                 3710 	.db #0xff	; 255
   4DEB AA                 3711 	.db #0xaa	; 170
   4DEC                    3712 _font_260:
   4DEC 00                 3713 	.db #0x00	; 0
   4DED 00                 3714 	.db #0x00	; 0
   4DEE FF                 3715 	.db #0xff	; 255
   4DEF 00                 3716 	.db #0x00	; 0
   4DF0 AA                 3717 	.db #0xaa	; 170
   4DF1 AA                 3718 	.db #0xaa	; 170
   4DF2 AA                 3719 	.db #0xaa	; 170
   4DF3 AA                 3720 	.db #0xaa	; 170
   4DF4 AA                 3721 	.db #0xaa	; 170
   4DF5 AA                 3722 	.db #0xaa	; 170
   4DF6 FF                 3723 	.db #0xff	; 255
   4DF7 00                 3724 	.db #0x00	; 0
   4DF8                    3725 _font_261:
   4DF8 00                 3726 	.db #0x00	; 0
   4DF9 00                 3727 	.db #0x00	; 0
   4DFA FF                 3728 	.db #0xff	; 255
   4DFB AA                 3729 	.db #0xaa	; 170
   4DFC AA                 3730 	.db #0xaa	; 170
   4DFD 00                 3731 	.db #0x00	; 0
   4DFE FF                 3732 	.db #0xff	; 255
   4DFF 00                 3733 	.db #0x00	; 0
   4E00 AA                 3734 	.db #0xaa	; 170
   4E01 00                 3735 	.db #0x00	; 0
   4E02 FF                 3736 	.db #0xff	; 255
   4E03 AA                 3737 	.db #0xaa	; 170
   4E04                    3738 _font_262:
   4E04 00                 3739 	.db #0x00	; 0
   4E05 00                 3740 	.db #0x00	; 0
   4E06 FF                 3741 	.db #0xff	; 255
   4E07 AA                 3742 	.db #0xaa	; 170
   4E08 AA                 3743 	.db #0xaa	; 170
   4E09 00                 3744 	.db #0x00	; 0
   4E0A FF                 3745 	.db #0xff	; 255
   4E0B 00                 3746 	.db #0x00	; 0
   4E0C AA                 3747 	.db #0xaa	; 170
   4E0D 00                 3748 	.db #0x00	; 0
   4E0E AA                 3749 	.db #0xaa	; 170
   4E0F 00                 3750 	.db #0x00	; 0
   4E10                    3751 _font_263:
   4E10 00                 3752 	.db #0x00	; 0
   4E11 00                 3753 	.db #0x00	; 0
   4E12 FF                 3754 	.db #0xff	; 255
   4E13 AA                 3755 	.db #0xaa	; 170
   4E14 AA                 3756 	.db #0xaa	; 170
   4E15 00                 3757 	.db #0x00	; 0
   4E16 AA                 3758 	.db #0xaa	; 170
   4E17 00                 3759 	.db #0x00	; 0
   4E18 AA                 3760 	.db #0xaa	; 170
   4E19 AA                 3761 	.db #0xaa	; 170
   4E1A FF                 3762 	.db #0xff	; 255
   4E1B AA                 3763 	.db #0xaa	; 170
   4E1C                    3764 _font_264:
   4E1C 00                 3765 	.db #0x00	; 0
   4E1D 00                 3766 	.db #0x00	; 0
   4E1E AA                 3767 	.db #0xaa	; 170
   4E1F AA                 3768 	.db #0xaa	; 170
   4E20 AA                 3769 	.db #0xaa	; 170
   4E21 AA                 3770 	.db #0xaa	; 170
   4E22 FF                 3771 	.db #0xff	; 255
   4E23 AA                 3772 	.db #0xaa	; 170
   4E24 AA                 3773 	.db #0xaa	; 170
   4E25 AA                 3774 	.db #0xaa	; 170
   4E26 AA                 3775 	.db #0xaa	; 170
   4E27 AA                 3776 	.db #0xaa	; 170
   4E28                    3777 _font_265:
   4E28 00                 3778 	.db #0x00	; 0
   4E29 00                 3779 	.db #0x00	; 0
   4E2A FF                 3780 	.db #0xff	; 255
   4E2B AA                 3781 	.db #0xaa	; 170
   4E2C 55                 3782 	.db #0x55	; 85	'U'
   4E2D 00                 3783 	.db #0x00	; 0
   4E2E 55                 3784 	.db #0x55	; 85	'U'
   4E2F 00                 3785 	.db #0x00	; 0
   4E30 55                 3786 	.db #0x55	; 85	'U'
   4E31 00                 3787 	.db #0x00	; 0
   4E32 FF                 3788 	.db #0xff	; 255
   4E33 AA                 3789 	.db #0xaa	; 170
   4E34                    3790 _font_266:
   4E34 00                 3791 	.db #0x00	; 0
   4E35 00                 3792 	.db #0x00	; 0
   4E36 FF                 3793 	.db #0xff	; 255
   4E37 AA                 3794 	.db #0xaa	; 170
   4E38 55                 3795 	.db #0x55	; 85	'U'
   4E39 00                 3796 	.db #0x00	; 0
   4E3A 55                 3797 	.db #0x55	; 85	'U'
   4E3B 00                 3798 	.db #0x00	; 0
   4E3C 55                 3799 	.db #0x55	; 85	'U'
   4E3D 00                 3800 	.db #0x00	; 0
   4E3E FF                 3801 	.db #0xff	; 255
   4E3F 00                 3802 	.db #0x00	; 0
   4E40                    3803 _font_267:
   4E40 00                 3804 	.db #0x00	; 0
   4E41 00                 3805 	.db #0x00	; 0
   4E42 AA                 3806 	.db #0xaa	; 170
   4E43 AA                 3807 	.db #0xaa	; 170
   4E44 AA                 3808 	.db #0xaa	; 170
   4E45 AA                 3809 	.db #0xaa	; 170
   4E46 FF                 3810 	.db #0xff	; 255
   4E47 00                 3811 	.db #0x00	; 0
   4E48 AA                 3812 	.db #0xaa	; 170
   4E49 AA                 3813 	.db #0xaa	; 170
   4E4A AA                 3814 	.db #0xaa	; 170
   4E4B AA                 3815 	.db #0xaa	; 170
   4E4C                    3816 _font_268:
   4E4C 00                 3817 	.db #0x00	; 0
   4E4D 00                 3818 	.db #0x00	; 0
   4E4E AA                 3819 	.db #0xaa	; 170
   4E4F 00                 3820 	.db #0x00	; 0
   4E50 AA                 3821 	.db #0xaa	; 170
   4E51 00                 3822 	.db #0x00	; 0
   4E52 AA                 3823 	.db #0xaa	; 170
   4E53 00                 3824 	.db #0x00	; 0
   4E54 AA                 3825 	.db #0xaa	; 170
   4E55 00                 3826 	.db #0x00	; 0
   4E56 FF                 3827 	.db #0xff	; 255
   4E57 AA                 3828 	.db #0xaa	; 170
   4E58                    3829 _font_269:
   4E58 00                 3830 	.db #0x00	; 0
   4E59 00                 3831 	.db #0x00	; 0
   4E5A AA                 3832 	.db #0xaa	; 170
   4E5B AA                 3833 	.db #0xaa	; 170
   4E5C FF                 3834 	.db #0xff	; 255
   4E5D AA                 3835 	.db #0xaa	; 170
   4E5E AA                 3836 	.db #0xaa	; 170
   4E5F AA                 3837 	.db #0xaa	; 170
   4E60 AA                 3838 	.db #0xaa	; 170
   4E61 AA                 3839 	.db #0xaa	; 170
   4E62 AA                 3840 	.db #0xaa	; 170
   4E63 AA                 3841 	.db #0xaa	; 170
   4E64                    3842 _font_270:
   4E64 00                 3843 	.db #0x00	; 0
   4E65 00                 3844 	.db #0x00	; 0
   4E66 FF                 3845 	.db #0xff	; 255
   4E67 AA                 3846 	.db #0xaa	; 170
   4E68 AA                 3847 	.db #0xaa	; 170
   4E69 AA                 3848 	.db #0xaa	; 170
   4E6A AA                 3849 	.db #0xaa	; 170
   4E6B AA                 3850 	.db #0xaa	; 170
   4E6C AA                 3851 	.db #0xaa	; 170
   4E6D AA                 3852 	.db #0xaa	; 170
   4E6E AA                 3853 	.db #0xaa	; 170
   4E6F AA                 3854 	.db #0xaa	; 170
   4E70                    3855 _font_271:
   4E70 00                 3856 	.db #0x00	; 0
   4E71 00                 3857 	.db #0x00	; 0
   4E72 FF                 3858 	.db #0xff	; 255
   4E73 AA                 3859 	.db #0xaa	; 170
   4E74 AA                 3860 	.db #0xaa	; 170
   4E75 AA                 3861 	.db #0xaa	; 170
   4E76 AA                 3862 	.db #0xaa	; 170
   4E77 AA                 3863 	.db #0xaa	; 170
   4E78 AA                 3864 	.db #0xaa	; 170
   4E79 AA                 3865 	.db #0xaa	; 170
   4E7A FF                 3866 	.db #0xff	; 255
   4E7B AA                 3867 	.db #0xaa	; 170
   4E7C                    3868 _font_272:
   4E7C 00                 3869 	.db #0x00	; 0
   4E7D 00                 3870 	.db #0x00	; 0
   4E7E FF                 3871 	.db #0xff	; 255
   4E7F AA                 3872 	.db #0xaa	; 170
   4E80 AA                 3873 	.db #0xaa	; 170
   4E81 AA                 3874 	.db #0xaa	; 170
   4E82 FF                 3875 	.db #0xff	; 255
   4E83 AA                 3876 	.db #0xaa	; 170
   4E84 AA                 3877 	.db #0xaa	; 170
   4E85 00                 3878 	.db #0x00	; 0
   4E86 AA                 3879 	.db #0xaa	; 170
   4E87 00                 3880 	.db #0x00	; 0
   4E88                    3881 _font_273:
   4E88 00                 3882 	.db #0x00	; 0
   4E89 00                 3883 	.db #0x00	; 0
   4E8A FF                 3884 	.db #0xff	; 255
   4E8B AA                 3885 	.db #0xaa	; 170
   4E8C AA                 3886 	.db #0xaa	; 170
   4E8D AA                 3887 	.db #0xaa	; 170
   4E8E AA                 3888 	.db #0xaa	; 170
   4E8F AA                 3889 	.db #0xaa	; 170
   4E90 AA                 3890 	.db #0xaa	; 170
   4E91 AA                 3891 	.db #0xaa	; 170
   4E92 FF                 3892 	.db #0xff	; 255
   4E93 00                 3893 	.db #0x00	; 0
   4E94                    3894 _font_274:
   4E94 00                 3895 	.db #0x00	; 0
   4E95 00                 3896 	.db #0x00	; 0
   4E96 FF                 3897 	.db #0xff	; 255
   4E97 AA                 3898 	.db #0xaa	; 170
   4E98 AA                 3899 	.db #0xaa	; 170
   4E99 AA                 3900 	.db #0xaa	; 170
   4E9A FF                 3901 	.db #0xff	; 255
   4E9B 00                 3902 	.db #0x00	; 0
   4E9C AA                 3903 	.db #0xaa	; 170
   4E9D AA                 3904 	.db #0xaa	; 170
   4E9E AA                 3905 	.db #0xaa	; 170
   4E9F AA                 3906 	.db #0xaa	; 170
   4EA0                    3907 _font_275:
   4EA0 00                 3908 	.db #0x00	; 0
   4EA1 00                 3909 	.db #0x00	; 0
   4EA2 55                 3910 	.db #0x55	; 85	'U'
   4EA3 AA                 3911 	.db #0xaa	; 170
   4EA4 AA                 3912 	.db #0xaa	; 170
   4EA5 00                 3913 	.db #0x00	; 0
   4EA6 55                 3914 	.db #0x55	; 85	'U'
   4EA7 00                 3915 	.db #0x00	; 0
   4EA8 00                 3916 	.db #0x00	; 0
   4EA9 AA                 3917 	.db #0xaa	; 170
   4EAA FF                 3918 	.db #0xff	; 255
   4EAB 00                 3919 	.db #0x00	; 0
   4EAC                    3920 _font_276:
   4EAC 00                 3921 	.db #0x00	; 0
   4EAD 00                 3922 	.db #0x00	; 0
   4EAE FF                 3923 	.db #0xff	; 255
   4EAF AA                 3924 	.db #0xaa	; 170
   4EB0 55                 3925 	.db #0x55	; 85	'U'
   4EB1 00                 3926 	.db #0x00	; 0
   4EB2 55                 3927 	.db #0x55	; 85	'U'
   4EB3 00                 3928 	.db #0x00	; 0
   4EB4 55                 3929 	.db #0x55	; 85	'U'
   4EB5 00                 3930 	.db #0x00	; 0
   4EB6 55                 3931 	.db #0x55	; 85	'U'
   4EB7 00                 3932 	.db #0x00	; 0
   4EB8                    3933 _font_277:
   4EB8 00                 3934 	.db #0x00	; 0
   4EB9 00                 3935 	.db #0x00	; 0
   4EBA AA                 3936 	.db #0xaa	; 170
   4EBB AA                 3937 	.db #0xaa	; 170
   4EBC AA                 3938 	.db #0xaa	; 170
   4EBD AA                 3939 	.db #0xaa	; 170
   4EBE AA                 3940 	.db #0xaa	; 170
   4EBF AA                 3941 	.db #0xaa	; 170
   4EC0 AA                 3942 	.db #0xaa	; 170
   4EC1 AA                 3943 	.db #0xaa	; 170
   4EC2 FF                 3944 	.db #0xff	; 255
   4EC3 AA                 3945 	.db #0xaa	; 170
   4EC4                    3946 _font_278:
   4EC4 00                 3947 	.db #0x00	; 0
   4EC5 00                 3948 	.db #0x00	; 0
   4EC6 AA                 3949 	.db #0xaa	; 170
   4EC7 AA                 3950 	.db #0xaa	; 170
   4EC8 AA                 3951 	.db #0xaa	; 170
   4EC9 AA                 3952 	.db #0xaa	; 170
   4ECA AA                 3953 	.db #0xaa	; 170
   4ECB AA                 3954 	.db #0xaa	; 170
   4ECC 55                 3955 	.db #0x55	; 85	'U'
   4ECD 00                 3956 	.db #0x00	; 0
   4ECE 55                 3957 	.db #0x55	; 85	'U'
   4ECF 00                 3958 	.db #0x00	; 0
   4ED0                    3959 _font_279:
   4ED0 00                 3960 	.db #0x00	; 0
   4ED1 00                 3961 	.db #0x00	; 0
   4ED2 AA                 3962 	.db #0xaa	; 170
   4ED3 AA                 3963 	.db #0xaa	; 170
   4ED4 AA                 3964 	.db #0xaa	; 170
   4ED5 AA                 3965 	.db #0xaa	; 170
   4ED6 AA                 3966 	.db #0xaa	; 170
   4ED7 AA                 3967 	.db #0xaa	; 170
   4ED8 FF                 3968 	.db #0xff	; 255
   4ED9 AA                 3969 	.db #0xaa	; 170
   4EDA AA                 3970 	.db #0xaa	; 170
   4EDB AA                 3971 	.db #0xaa	; 170
   4EDC                    3972 _font_280:
   4EDC 00                 3973 	.db #0x00	; 0
   4EDD 00                 3974 	.db #0x00	; 0
   4EDE AA                 3975 	.db #0xaa	; 170
   4EDF AA                 3976 	.db #0xaa	; 170
   4EE0 AA                 3977 	.db #0xaa	; 170
   4EE1 AA                 3978 	.db #0xaa	; 170
   4EE2 55                 3979 	.db #0x55	; 85	'U'
   4EE3 00                 3980 	.db #0x00	; 0
   4EE4 AA                 3981 	.db #0xaa	; 170
   4EE5 AA                 3982 	.db #0xaa	; 170
   4EE6 AA                 3983 	.db #0xaa	; 170
   4EE7 AA                 3984 	.db #0xaa	; 170
   4EE8                    3985 _font_281:
   4EE8 00                 3986 	.db #0x00	; 0
   4EE9 00                 3987 	.db #0x00	; 0
   4EEA AA                 3988 	.db #0xaa	; 170
   4EEB AA                 3989 	.db #0xaa	; 170
   4EEC AA                 3990 	.db #0xaa	; 170
   4EED AA                 3991 	.db #0xaa	; 170
   4EEE FF                 3992 	.db #0xff	; 255
   4EEF AA                 3993 	.db #0xaa	; 170
   4EF0 55                 3994 	.db #0x55	; 85	'U'
   4EF1 00                 3995 	.db #0x00	; 0
   4EF2 55                 3996 	.db #0x55	; 85	'U'
   4EF3 00                 3997 	.db #0x00	; 0
   4EF4                    3998 _font_282:
   4EF4 00                 3999 	.db #0x00	; 0
   4EF5 00                 4000 	.db #0x00	; 0
   4EF6 FF                 4001 	.db #0xff	; 255
   4EF7 AA                 4002 	.db #0xaa	; 170
   4EF8 00                 4003 	.db #0x00	; 0
   4EF9 AA                 4004 	.db #0xaa	; 170
   4EFA 55                 4005 	.db #0x55	; 85	'U'
   4EFB 00                 4006 	.db #0x00	; 0
   4EFC AA                 4007 	.db #0xaa	; 170
   4EFD 00                 4008 	.db #0x00	; 0
   4EFE FF                 4009 	.db #0xff	; 255
   4EFF AA                 4010 	.db #0xaa	; 170
   4F00                    4011 _font_283:
   4F00 00                 4012 	.db #0x00	; 0
   4F01 00                 4013 	.db #0x00	; 0
   4F02 00                 4014 	.db #0x00	; 0
   4F03 AA                 4015 	.db #0xaa	; 170
   4F04 55                 4016 	.db #0x55	; 85	'U'
   4F05 00                 4017 	.db #0x00	; 0
   4F06 55                 4018 	.db #0x55	; 85	'U'
   4F07 00                 4019 	.db #0x00	; 0
   4F08 55                 4020 	.db #0x55	; 85	'U'
   4F09 00                 4021 	.db #0x00	; 0
   4F0A 00                 4022 	.db #0x00	; 0
   4F0B AA                 4023 	.db #0xaa	; 170
   4F0C                    4024 _font_284:
   4F0C 00                 4025 	.db #0x00	; 0
   4F0D 00                 4026 	.db #0x00	; 0
   4F0E 55                 4027 	.db #0x55	; 85	'U'
   4F0F 00                 4028 	.db #0x00	; 0
   4F10 55                 4029 	.db #0x55	; 85	'U'
   4F11 00                 4030 	.db #0x00	; 0
   4F12 55                 4031 	.db #0x55	; 85	'U'
   4F13 00                 4032 	.db #0x00	; 0
   4F14 55                 4033 	.db #0x55	; 85	'U'
   4F15 00                 4034 	.db #0x00	; 0
   4F16 55                 4035 	.db #0x55	; 85	'U'
   4F17 00                 4036 	.db #0x00	; 0
   4F18                    4037 _font_285:
   4F18 00                 4038 	.db #0x00	; 0
   4F19 00                 4039 	.db #0x00	; 0
   4F1A 55                 4040 	.db #0x55	; 85	'U'
   4F1B 00                 4041 	.db #0x00	; 0
   4F1C 00                 4042 	.db #0x00	; 0
   4F1D AA                 4043 	.db #0xaa	; 170
   4F1E 00                 4044 	.db #0x00	; 0
   4F1F AA                 4045 	.db #0xaa	; 170
   4F20 00                 4046 	.db #0x00	; 0
   4F21 AA                 4047 	.db #0xaa	; 170
   4F22 55                 4048 	.db #0x55	; 85	'U'
   4F23 00                 4049 	.db #0x00	; 0
   4F24                    4050 _font_286:
   4F24 00                 4051 	.db #0x00	; 0
   4F25 00                 4052 	.db #0x00	; 0
   4F26 55                 4053 	.db #0x55	; 85	'U'
   4F27 AA                 4054 	.db #0xaa	; 170
   4F28 AA                 4055 	.db #0xaa	; 170
   4F29 AA                 4056 	.db #0xaa	; 170
   4F2A 00                 4057 	.db #0x00	; 0
   4F2B 00                 4058 	.db #0x00	; 0
   4F2C 00                 4059 	.db #0x00	; 0
   4F2D 00                 4060 	.db #0x00	; 0
   4F2E 00                 4061 	.db #0x00	; 0
   4F2F 00                 4062 	.db #0x00	; 0
   4F30                    4063 _font_287:
   4F30 0A                 4064 	.db #0x0a	; 10
   4F31 00                 4065 	.db #0x00	; 0
   4F32 00                 4066 	.db #0x00	; 0
   4F33 00                 4067 	.db #0x00	; 0
   4F34 00                 4068 	.db #0x00	; 0
   4F35 00                 4069 	.db #0x00	; 0
   4F36 00                 4070 	.db #0x00	; 0
   4F37 00                 4071 	.db #0x00	; 0
   4F38 00                 4072 	.db #0x00	; 0
   4F39 00                 4073 	.db #0x00	; 0
   4F3A 00                 4074 	.db #0x00	; 0
   4F3B 00                 4075 	.db #0x00	; 0
   4F3C                    4076 _font_ts:
   4F3C BC 41              4077 	.dw _font_000
   4F3E C8 41              4078 	.dw _font_001
   4F40 D4 41              4079 	.dw _font_002
   4F42 E0 41              4080 	.dw _font_003
   4F44 EC 41              4081 	.dw _font_004
   4F46 F8 41              4082 	.dw _font_005
   4F48 04 42              4083 	.dw _font_006
   4F4A 10 42              4084 	.dw _font_007
   4F4C 1C 42              4085 	.dw _font_008
   4F4E 28 42              4086 	.dw _font_009
   4F50 34 42              4087 	.dw _font_010
   4F52 40 42              4088 	.dw _font_011
   4F54 4C 42              4089 	.dw _font_012
   4F56 58 42              4090 	.dw _font_013
   4F58 64 42              4091 	.dw _font_014
   4F5A 70 42              4092 	.dw _font_015
   4F5C 7C 42              4093 	.dw _font_016
   4F5E 88 42              4094 	.dw _font_017
   4F60 94 42              4095 	.dw _font_018
   4F62 A0 42              4096 	.dw _font_019
   4F64 AC 42              4097 	.dw _font_020
   4F66 B8 42              4098 	.dw _font_021
   4F68 C4 42              4099 	.dw _font_022
   4F6A D0 42              4100 	.dw _font_023
   4F6C DC 42              4101 	.dw _font_024
   4F6E E8 42              4102 	.dw _font_025
   4F70 F4 42              4103 	.dw _font_026
   4F72 00 43              4104 	.dw _font_027
   4F74 0C 43              4105 	.dw _font_028
   4F76 18 43              4106 	.dw _font_029
   4F78 24 43              4107 	.dw _font_030
   4F7A 30 43              4108 	.dw _font_031
   4F7C 3C 43              4109 	.dw _font_032
   4F7E 48 43              4110 	.dw _font_033
   4F80 54 43              4111 	.dw _font_034
   4F82 60 43              4112 	.dw _font_035
   4F84 6C 43              4113 	.dw _font_036
   4F86 78 43              4114 	.dw _font_037
   4F88 84 43              4115 	.dw _font_038
   4F8A 90 43              4116 	.dw _font_039
   4F8C 9C 43              4117 	.dw _font_040
   4F8E A8 43              4118 	.dw _font_041
   4F90 B4 43              4119 	.dw _font_042
   4F92 C0 43              4120 	.dw _font_043
   4F94 CC 43              4121 	.dw _font_044
   4F96 D8 43              4122 	.dw _font_045
   4F98 E4 43              4123 	.dw _font_046
   4F9A F0 43              4124 	.dw _font_047
   4F9C FC 43              4125 	.dw _font_048
   4F9E 08 44              4126 	.dw _font_049
   4FA0 14 44              4127 	.dw _font_050
   4FA2 20 44              4128 	.dw _font_051
   4FA4 2C 44              4129 	.dw _font_052
   4FA6 38 44              4130 	.dw _font_053
   4FA8 44 44              4131 	.dw _font_054
   4FAA 50 44              4132 	.dw _font_055
   4FAC 5C 44              4133 	.dw _font_056
   4FAE 68 44              4134 	.dw _font_057
   4FB0 74 44              4135 	.dw _font_058
   4FB2 80 44              4136 	.dw _font_059
   4FB4 8C 44              4137 	.dw _font_060
   4FB6 98 44              4138 	.dw _font_061
   4FB8 A4 44              4139 	.dw _font_062
   4FBA B0 44              4140 	.dw _font_063
   4FBC BC 44              4141 	.dw _font_064
   4FBE C8 44              4142 	.dw _font_065
   4FC0 D4 44              4143 	.dw _font_066
   4FC2 E0 44              4144 	.dw _font_067
   4FC4 EC 44              4145 	.dw _font_068
   4FC6 F8 44              4146 	.dw _font_069
   4FC8 04 45              4147 	.dw _font_070
   4FCA 10 45              4148 	.dw _font_071
   4FCC 1C 45              4149 	.dw _font_072
   4FCE 28 45              4150 	.dw _font_073
   4FD0 34 45              4151 	.dw _font_074
   4FD2 40 45              4152 	.dw _font_075
   4FD4 4C 45              4153 	.dw _font_076
   4FD6 58 45              4154 	.dw _font_077
   4FD8 64 45              4155 	.dw _font_078
   4FDA 70 45              4156 	.dw _font_079
   4FDC 7C 45              4157 	.dw _font_080
   4FDE 88 45              4158 	.dw _font_081
   4FE0 94 45              4159 	.dw _font_082
   4FE2 A0 45              4160 	.dw _font_083
   4FE4 AC 45              4161 	.dw _font_084
   4FE6 B8 45              4162 	.dw _font_085
   4FE8 C4 45              4163 	.dw _font_086
   4FEA D0 45              4164 	.dw _font_087
   4FEC DC 45              4165 	.dw _font_088
   4FEE E8 45              4166 	.dw _font_089
   4FF0 F4 45              4167 	.dw _font_090
   4FF2 00 46              4168 	.dw _font_091
   4FF4 0C 46              4169 	.dw _font_092
   4FF6 18 46              4170 	.dw _font_093
   4FF8 24 46              4171 	.dw _font_094
   4FFA 30 46              4172 	.dw _font_095
   4FFC 3C 46              4173 	.dw _font_096
   4FFE 48 46              4174 	.dw _font_097
   5000 54 46              4175 	.dw _font_098
   5002 60 46              4176 	.dw _font_099
   5004 6C 46              4177 	.dw _font_100
   5006 78 46              4178 	.dw _font_101
   5008 84 46              4179 	.dw _font_102
   500A 90 46              4180 	.dw _font_103
   500C 9C 46              4181 	.dw _font_104
   500E A8 46              4182 	.dw _font_105
   5010 B4 46              4183 	.dw _font_106
   5012 C0 46              4184 	.dw _font_107
   5014 CC 46              4185 	.dw _font_108
   5016 D8 46              4186 	.dw _font_109
   5018 E4 46              4187 	.dw _font_110
   501A F0 46              4188 	.dw _font_111
   501C FC 46              4189 	.dw _font_112
   501E 08 47              4190 	.dw _font_113
   5020 14 47              4191 	.dw _font_114
   5022 20 47              4192 	.dw _font_115
   5024 2C 47              4193 	.dw _font_116
   5026 38 47              4194 	.dw _font_117
   5028 44 47              4195 	.dw _font_118
   502A 50 47              4196 	.dw _font_119
   502C 5C 47              4197 	.dw _font_120
   502E 68 47              4198 	.dw _font_121
   5030 74 47              4199 	.dw _font_122
   5032 80 47              4200 	.dw _font_123
   5034 8C 47              4201 	.dw _font_124
   5036 98 47              4202 	.dw _font_125
   5038 A4 47              4203 	.dw _font_126
   503A B0 47              4204 	.dw _font_127
   503C BC 47              4205 	.dw _font_128
   503E C8 47              4206 	.dw _font_129
   5040 D4 47              4207 	.dw _font_130
   5042 E0 47              4208 	.dw _font_131
   5044 EC 47              4209 	.dw _font_132
   5046 F8 47              4210 	.dw _font_133
   5048 04 48              4211 	.dw _font_134
   504A 10 48              4212 	.dw _font_135
   504C 1C 48              4213 	.dw _font_136
   504E 28 48              4214 	.dw _font_137
   5050 34 48              4215 	.dw _font_138
   5052 40 48              4216 	.dw _font_139
   5054 4C 48              4217 	.dw _font_140
   5056 58 48              4218 	.dw _font_141
   5058 64 48              4219 	.dw _font_142
   505A 70 48              4220 	.dw _font_143
   505C 7C 48              4221 	.dw _font_144
   505E 88 48              4222 	.dw _font_145
   5060 94 48              4223 	.dw _font_146
   5062 A0 48              4224 	.dw _font_147
   5064 AC 48              4225 	.dw _font_148
   5066 B8 48              4226 	.dw _font_149
   5068 C4 48              4227 	.dw _font_150
   506A D0 48              4228 	.dw _font_151
   506C DC 48              4229 	.dw _font_152
   506E E8 48              4230 	.dw _font_153
   5070 F4 48              4231 	.dw _font_154
   5072 00 49              4232 	.dw _font_155
   5074 0C 49              4233 	.dw _font_156
   5076 18 49              4234 	.dw _font_157
   5078 24 49              4235 	.dw _font_158
   507A 30 49              4236 	.dw _font_159
   507C 3C 49              4237 	.dw _font_160
   507E 48 49              4238 	.dw _font_161
   5080 54 49              4239 	.dw _font_162
   5082 60 49              4240 	.dw _font_163
   5084 6C 49              4241 	.dw _font_164
   5086 78 49              4242 	.dw _font_165
   5088 84 49              4243 	.dw _font_166
   508A 90 49              4244 	.dw _font_167
   508C 9C 49              4245 	.dw _font_168
   508E A8 49              4246 	.dw _font_169
   5090 B4 49              4247 	.dw _font_170
   5092 C0 49              4248 	.dw _font_171
   5094 CC 49              4249 	.dw _font_172
   5096 D8 49              4250 	.dw _font_173
   5098 E4 49              4251 	.dw _font_174
   509A F0 49              4252 	.dw _font_175
   509C FC 49              4253 	.dw _font_176
   509E 08 4A              4254 	.dw _font_177
   50A0 14 4A              4255 	.dw _font_178
   50A2 20 4A              4256 	.dw _font_179
   50A4 2C 4A              4257 	.dw _font_180
   50A6 38 4A              4258 	.dw _font_181
   50A8 44 4A              4259 	.dw _font_182
   50AA 50 4A              4260 	.dw _font_183
   50AC 5C 4A              4261 	.dw _font_184
   50AE 68 4A              4262 	.dw _font_185
   50B0 74 4A              4263 	.dw _font_186
   50B2 80 4A              4264 	.dw _font_187
   50B4 8C 4A              4265 	.dw _font_188
   50B6 98 4A              4266 	.dw _font_189
   50B8 A4 4A              4267 	.dw _font_190
   50BA B0 4A              4268 	.dw _font_191
   50BC BC 4A              4269 	.dw _font_192
   50BE C8 4A              4270 	.dw _font_193
   50C0 D4 4A              4271 	.dw _font_194
   50C2 E0 4A              4272 	.dw _font_195
   50C4 EC 4A              4273 	.dw _font_196
   50C6 F8 4A              4274 	.dw _font_197
   50C8 04 4B              4275 	.dw _font_198
   50CA 10 4B              4276 	.dw _font_199
   50CC 1C 4B              4277 	.dw _font_200
   50CE 28 4B              4278 	.dw _font_201
   50D0 34 4B              4279 	.dw _font_202
   50D2 40 4B              4280 	.dw _font_203
   50D4 4C 4B              4281 	.dw _font_204
   50D6 58 4B              4282 	.dw _font_205
   50D8 64 4B              4283 	.dw _font_206
   50DA 70 4B              4284 	.dw _font_207
   50DC 7C 4B              4285 	.dw _font_208
   50DE 88 4B              4286 	.dw _font_209
   50E0 94 4B              4287 	.dw _font_210
   50E2 A0 4B              4288 	.dw _font_211
   50E4 AC 4B              4289 	.dw _font_212
   50E6 B8 4B              4290 	.dw _font_213
   50E8 C4 4B              4291 	.dw _font_214
   50EA D0 4B              4292 	.dw _font_215
   50EC DC 4B              4293 	.dw _font_216
   50EE E8 4B              4294 	.dw _font_217
   50F0 F4 4B              4295 	.dw _font_218
   50F2 00 4C              4296 	.dw _font_219
   50F4 0C 4C              4297 	.dw _font_220
   50F6 18 4C              4298 	.dw _font_221
   50F8 24 4C              4299 	.dw _font_222
   50FA 30 4C              4300 	.dw _font_223
   50FC 3C 4C              4301 	.dw _font_224
   50FE 48 4C              4302 	.dw _font_225
   5100 54 4C              4303 	.dw _font_226
   5102 60 4C              4304 	.dw _font_227
   5104 6C 4C              4305 	.dw _font_228
   5106 78 4C              4306 	.dw _font_229
   5108 84 4C              4307 	.dw _font_230
   510A 90 4C              4308 	.dw _font_231
   510C 9C 4C              4309 	.dw _font_232
   510E A8 4C              4310 	.dw _font_233
   5110 B4 4C              4311 	.dw _font_234
   5112 C0 4C              4312 	.dw _font_235
   5114 CC 4C              4313 	.dw _font_236
   5116 D8 4C              4314 	.dw _font_237
   5118 E4 4C              4315 	.dw _font_238
   511A F0 4C              4316 	.dw _font_239
   511C FC 4C              4317 	.dw _font_240
   511E 08 4D              4318 	.dw _font_241
   5120 14 4D              4319 	.dw _font_242
   5122 20 4D              4320 	.dw _font_243
   5124 2C 4D              4321 	.dw _font_244
   5126 38 4D              4322 	.dw _font_245
   5128 44 4D              4323 	.dw _font_246
   512A 50 4D              4324 	.dw _font_247
   512C 5C 4D              4325 	.dw _font_248
   512E 68 4D              4326 	.dw _font_249
   5130 74 4D              4327 	.dw _font_250
   5132 80 4D              4328 	.dw _font_251
   5134 8C 4D              4329 	.dw _font_252
   5136 98 4D              4330 	.dw _font_253
   5138 A4 4D              4331 	.dw _font_254
   513A B0 4D              4332 	.dw _font_255
   513C BC 4D              4333 	.dw _font_256
   513E C8 4D              4334 	.dw _font_257
   5140 D4 4D              4335 	.dw _font_258
   5142 E0 4D              4336 	.dw _font_259
   5144 EC 4D              4337 	.dw _font_260
   5146 F8 4D              4338 	.dw _font_261
   5148 04 4E              4339 	.dw _font_262
   514A 10 4E              4340 	.dw _font_263
   514C 1C 4E              4341 	.dw _font_264
   514E 28 4E              4342 	.dw _font_265
   5150 34 4E              4343 	.dw _font_266
   5152 40 4E              4344 	.dw _font_267
   5154 4C 4E              4345 	.dw _font_268
   5156 58 4E              4346 	.dw _font_269
   5158 64 4E              4347 	.dw _font_270
   515A 70 4E              4348 	.dw _font_271
   515C 7C 4E              4349 	.dw _font_272
   515E 88 4E              4350 	.dw _font_273
   5160 94 4E              4351 	.dw _font_274
   5162 A0 4E              4352 	.dw _font_275
   5164 AC 4E              4353 	.dw _font_276
   5166 B8 4E              4354 	.dw _font_277
   5168 C4 4E              4355 	.dw _font_278
   516A D0 4E              4356 	.dw _font_279
   516C DC 4E              4357 	.dw _font_280
   516E E8 4E              4358 	.dw _font_281
   5170 F4 4E              4359 	.dw _font_282
   5172 00 4F              4360 	.dw _font_283
   5174 0C 4F              4361 	.dw _font_284
   5176 18 4F              4362 	.dw _font_285
   5178 24 4F              4363 	.dw _font_286
   517A 30 4F              4364 	.dw _font_287
                           4365 	.area _INITIALIZER
                           4366 	.area _CABS (ABS)
