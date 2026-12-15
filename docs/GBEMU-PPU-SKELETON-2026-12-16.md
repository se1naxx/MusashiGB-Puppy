# GBEmu骨格確認：PPU（2026-12-16、Puppy66）

基準: `se1naxx/MusashiGB-Puppy` main `bb04b7b`（Puppy66）。
GBEmu原典 `~/workspace/gbemu/GBEmu/src/core/gb.c`（1972行）と現行
`src/core/gb.c` のPPUを突き合わせた。既存記録
`docs/NOPAN-PPU-2026-12-16.md`（Pan Docsを根拠にしない再判定）と
GBEmu再監査PPU P1〜P17を前提に、**素朴化後も残っている継承骨格**を洗う。

根拠に使えるのは公式マニュアル（Nintendo Game Boy Programming
Manual v1.1、DMG-06-4216-001-B、1999-12-03。章節はNOPAN記録の
引用範囲のみ）、特許、データシート、実機物理観測、取扱説明書のみ。
Pan Docs・他エミュレータ・テスト期待値は根拠にしていない。
特許・データシート・取扱説明書で新たに裏付けられたPPU項目は
今回なかった（NOPAN記録と同じ結論）。裏付けられない骨格は
不明明記、未実装、または素朴化のいずれかにした。スコア低下可。
測定は統括が行う。本書は測定主張ではない。

## 結論の要約

- P1〜P17の較正定数・分岐はPuppy66時点でほぼ除去済みだった。
  残っていた実行可能な継承残骸は5件で、今回除去・素朴化した
  （下記「今回の変更」）。
- 残る骨格は「dot-by-dot FIFOという形そのもの」と、その帰結
  （push条件、merge位置、emergentなstall、sample点の置き方）。
  これはマニュアルに手順の記載がなく、一次資料では裏付け
  られない。**不明な素朴構造として明記して保持**する。
  描画を成立させる最小構造であり、実機手順の主張ではない。
- マニュアルで裏付けられる範囲はNOPAN記録の通り
  （フレーム幾何の算術、mode意味・順序、レジスタ意味、
  アクセス遮断表、優先順位、窓座標、パレット自動増加等）。

## P1〜P17の現状（GBEmu再監査との対応）

| # | GBEmu骨格 | Puppy66時点 | 今回 |
|---|---|---|---|
| P1 priming（FDELAY=5、drop8=7、scrollPhase live比較） | ダミーfetch除去。scrollPhase/dcount/drop8の形は残るが drop8=SCX&7 をmode3開始でラッチする素朴形 | スプライト位置の幾何を修正（後述） |
| P2 MODE0_EARLY=8→6＋spritePendingガード | 早期mode0除去。spritePendingガードだけ残存 | **ガード除去**。mode3は160px出力＋開始済みfetch完了で終了（素朴） |
| P3 LCD-on（dot4、skipFrame=1、初ラインmode0） | dot0・通常mode2・CGBのみskipFrame=2（マニュアル「最大2フレーム」の素朴値）、DMG 0 | 変更なし。不明明記済み |
| P4 VBL_OAM_IRQ | 除去 | — |
| P5 lcdcFetchB遅延ビュー | 除去、live参照 | — |
| P6 中間書き込み（old\|new等）＋pendDots着地機構 | 中間値除去。ただし `ppuDot` 内の pendDots 実行が残存し、旧ステートで pendDots>0 なら書き込みが発火し得た | **実行除去**（フィールドはレイアウトのみ、毎dot 0化） |
| P7 窓トリガ群（winReady、WX=0表、WX+6、blank pixel） | 除去。ただし wxJust（同一ライン再トリガ禁止）と、LCDC.5オフ時に窓fetcher位置のままBGへ戻るfallbackが残存 | **両方除去**。開始した窓はライン末までfetch（素朴）。再トリガは幾何の等号判定のみ |
| P8 スプライトfetch分解（sprWait、5dot、bgN>0ゲート、CGB fetch継続） | 除去。trigger pos/m、X=0/X≥168 skip、通過skipは残る | pos幾何修正（後述）。skipは座標原点からの素朴判断として不明明記済み |
| P9 OAM scan非対称（DMG分散/CGB一括） | 両機種 mode2中1dotに1物体（40dot）。mode3開始時の一括finishが残る | 状態修復用と明記。Xをscanで見ないためX=0/X≥168も10個に数える点を追加明記（不明） |
| P10 fetcher sample点（アドレス形成/read分割、SCY段ごと、revD） | 3読み各1dot、live参照。frowは書くだけの死フィールド | 死フィールド明記。CGB attrはmap読みと同dotに読む（2バンク同時読み）点は素朴構造の一部として不明 |
| P11 STAT辺条件（凍結、statLine=1初期化） | OR＋立ち上がり（素朴）、初期statLine=0。ただし$FF50受け渡しでstatLine未リセット | **受け渡しで0化** |
| P12 blocked窓（read/write非対称、dot4/82） | マニュアルの表のみ、読み$FF・書き破棄は不明な素朴値 | 変更なし |
| P13 HDMA発火点・cancel読み戻し | mode3→0遷移dotで一括、cancelは次HBlank（マニュアル）、読み戻し不明 | 書き込み位相の不統一を明記（後述） |
| P14 パレット/互換集合 | 初期値0（不明）、互換は未実装、index mask $BF | 書き込み着地を統一（後述） |
| P15 hwPpuPhase | 全機種 LY=0/dot=0/mode2（不明な素朴位相） | 変更なし |
| P16 OBJ OFF mid-fetch放棄 | 除去。fetchは完了し出力段で抑制 | sample点不明として明記追加 |
| P17 倍速/STOP | dot率は実時間基準、STOP凍結、速度切替pause中PPU進行（素朴） | 変更なし |

## 今回の変更（src/core/gb.c）

1. **pendDots実行の除去**（P6残骸）。GBEmuの着地機構が
   `ppuDot` に残っていた。フィールドはステートレイアウト
   維持のため残し、実行しない。
2. **spritePendingガード除去**（P2残骸）。
3. **wxJust除去＋窓fallback除去**（P7残骸）。LCDC.5を
   行中で切っても開始済みの窓はライン末までfetchする
   （マニュアルに記載なし、不明な素朴形）。
4. **fine-scroll中のスプライト位置幾何の修正**。
   旧 `pos=-8+dcount` では SCX&7>0 のとき左端スプライト
   （X=8等）が「通過済み」としてskipされ得た。素朴幾何
   `pos=-(drop8-dcount)`（次出力ピクセルのx）に統一。
   実機主張ではなく、自前構造内部の整合。
5. **PPUレジスタ書き込み着地の統一**。VBK $FF4F と
   パレット $FF68–$FF6B が汎用経路（2dot→書き込み→2dot）
   で、$FF40–$FF4B の dot0 着地と食い違っていた。
   全てdot0（不明な素朴位相）に統一。HDMA $FF51–$FF55 と
   DMA $FF46 は汎用経路のままで、不明と明記した。
6. **$FF50受け渡しで statLine=0**（初期STATライン不明）。
7. 骨格の不明明記をコード内コメントへ追加（下表）。

## 残る継承骨格と処置

| 骨格 | 一次資料の範囲 | 処置 |
|---|---|---|
| dot-by-dot FIFO全体：8px BG FIFO（空のときだけpush）、8slot OBJシフトレジスタ（出力より先にmerge）、1dotに1px出力、FIFO非空の間fetcher停止 | マニュアルにfetcher/FIFO手順なし | **不明な素朴構造として保持・明記**。実機手順の主張ではない |
| emergent stall：初ピクセルはmode3開始からfetch 3dot後、窓開始で出力2dot喪失、スプライトfetchで出力2dot喪失 | 記載なし（Appendix 1はHBlank長がOBJで変わることのみ） | 不明明記。数値は構造の帰結で導出値ではない |
| fetcher 3読み（map→low→high、各1dot）、fxはhigh段で++、CGB attrはmapと同dot、SCX上位bit・SCY・LCDCは読みごとlive、SCX下位3bitだけmode3開始ラッチ | タイル/マップ配置・スクロール意味のみ | 不明明記。sample点は全て素朴選択 |
| CGB BG attr bit配置（palette/bank/flip/priorityの解釈）、OBJ attr bitの詳細 | OBJ属性フラグ一覧はsec.1.7。BG attr bit配置は今回一次テキストで再確認できず | **不明明記して保持**。裏付け済みとは言わない |
| スプライトtrigger：出力xが物体左端に一致したdotでlow読み、次dot high読み＋merge。同xはOAM順に順次fetch。透明ピクセルはmergeせず優先も塞がない | 優先順位規則はsec.1.8/1.9 | trigger/merge時点は不明明記 |
| 窓trigger：毎dot等号 `lx==WX-7`、WX/WY/LCDC live。行中WX書き込みが前方なら同ラインで開始、後方なら開始しない。窓開始でBG FIFO破棄、OBJ FIFOは保持。winLineは開始ラインごとに++（-1開始） | 窓座標・WX範囲はsec.1.5/1.6・Appendix 1 | 幾何は素朴・不明明記 |
| mode遷移：dot++後に判定、mode2はdot1–40でscan、dot40でmode3、160pxでmode0、dot456でLY++、LY144でVBlank IF＋dispコピー | mode意味・順序、LY範囲、フレーム幾何の算術 | 遷移dotは不明明記済み |
| STAT：選択源OR＋立ち上がり、updateStatの呼び出し点（遷移・行折り返し・STAT/LYC/LCDC書き込み）のみで評価。LYC一致は保存値（lycCoinc） | STAT選択・一致フラグはsec.1.6 | エッジ/レベル不明、素朴形として明記済み |
| アクセス遮断：mode表のみ。OAMはLY<144条件付き、VRAMはmode3のみ、パレット/VBK/HDMAレジスタは遮断なし、LCDオフ中は遮断なし | 遮断表はsec.1.6 | 読み値・書き破棄・境界dotは不明明記済み |
| パレット/BGP/OBP/LCDC.0/.1は出力dotでlive参照。行中書き込みは次ピクセルから効く | レジスタ意味のみ | sample点不明として明記追加 |
| 書き込みdot0着地 vs 読みの分割ストローブ（2dot→読み→2dot）の非対称 | 記載なし | 継承ストローブ構造として不明明記追加 |
| 初期位相 LY=0/dot=0/mode2、LCDオン位相同、LCDオフでLY/dot/mode=0、fetcher状態は次mode3開始でリセット | LCDC初期値・LY即0・CGB白画面最大2フレーム | 位相は不明明記済み |
| fb/disp二重バッファ、VBlankコピー、skipFrame、LCDオフ白画面fill、SGB描画 | — | ホスト表示として分離明記。ハードウェア主張ではない |
| 重複・死フィールド（mode/statMode/regMode、lycCoinc、fdelay/ftimer/discard/firstFetch/winFetching/insertPx/wxJust/m3len/wyTrig/frow/sprWait/noWinGlitch/palGlitch/pend*） | — | ステートレイアウト残骸。別々のハードウェアラッチではないと明記 |
| HDMA：遷移dot一括コピー、stallは次命令境界で消費、再書き込みでremain再装填、cancelは長さbit無視 | 16B/HBlank・開始/停止時期はsec.1.8系 | 発火dot・可視化時刻・読み戻しは不明明記済み |
| STOP凍結、倍速でもdot実時間、速度切替pause中PPU進行 | STOPで発振停止、HDMA率固定 | 凍結範囲は不明明記済み（CPU領域と共通） |

## 確認

- `gcc -std=c11 -Wall -Wextra -c src/core/gb.c` 通過。
  警告7件は基準 `bb04b7b` と同数・同内容（新規警告なし）。
- 合成ROM（BGP=$E4、SCX=7、無限ループ、boot_anim=0）で
  10フレーム実行しクラッシュなし、framebuffer取得確認。
  スコア測定はしていない（統括が行う）。
- `offsetof(GB, mbc) == 141920` の静的アサート不変。
  ステートレイアウト変更なし。
- push/PR/マージなし。差分は隔離worktreeに残す。
