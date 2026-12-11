# 動かしてわかるクリアランス
**(Clearance in Motion — Diffusion and Convection Teaching Tool for Hemodialysis)**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
![Platform](https://img.shields.io/badge/Platform-Web%20Browser-green)
![Language](https://img.shields.io/badge/Language-日本語%20%2F%20English-orange)

<table>
<tr>
<td valign="top" width="480">

English: [README.md](README.md)

血液透析（HD）・前希釈オンラインHDF・後希釈オンラインHDFで、**尿素（小分子）とβ2-MG（中分子）のクリアランス**がどう変わるかを、条件を動かしながら比べる教育用ツールです。血流量・透析液の総供給流量・前希釈と後希釈の補充速度・除水速度・膜面積・ヘマトクリットをスライダーで動かすと、3方式の棒グラフが「拡散の推定分」と「濾過による上乗せの推定分」に分かれてリアルタイムに変わります。

「尿素の棒はほとんど動かないのに、β2-MGの棒だけ伸びる」「前希釈は同じ補充量では効きが落ちる」「後希釈は濾過率の壁で量を増やせない」「オンラインHDFでは補充液を透析液から取るので、拡散が落ちる」といった関係を、数式を使わずに目で確かめられます。

[動かしてわかるTMP](https://github.com/kariagepompadour/hemodialysis-tmp-simulator)（圧と濾過）と対になる教材です。

**公開デモ:** https://kariagepompadour.github.io/hemodialysis-clearance-simulator/

**推奨環境:** PC・タブレット・スマホのいずれでも操作できます。スマホでは、棒グラフを画面上部に固定したまま、その下のスライダーを操作できます。

**不具合報告・ご意見:** アプリ上部の「📮 不具合報告」ボタン、または[こちらのフォーム](https://docs.google.com/forms/d/e/1FAIpQLSeFubPbCMs8x3hFxMKXE5KsN56Ke3uGzG4L-SAMbI5nE-nPog/viewform)から（個別のご返信はお約束できません）

</td>
<td valign="top" width="320">

<img src="poster_ja.png" width="320" alt="動かしてわかるクリアランス ポスター（日本語）">

</td>
</tr>
</table>

> **⚠️ 免責事項 / Medical Disclaimer**
> 本ツールは教育用の教材であり、実際の医療機器の操作や臨床診断・治療の代替となるものではありません。表示する値は、決まった式と**仮の膜パラメータ**で計算した、治療開始時点の瞬間クリアランスの推定値です。治療中の濃度変化、内部濾過、タンパクの付着、吸着、再循環などは含めておらず、実機・実測の値を再現するものではありません。各治療法の臨床的な優劣は扱いません。

---

## 主な特徴

1. **画面は4つのタブに分かれています**
   - 🎛 シミュレーター：棒グラフ・スライダー・各方式の条件表だけのシンプルな操作画面。補充速度と除水速度は mL/min に加えて、1回あたりの量（例：48 L/4h）も並べて表示します。
   - 🎞 しくみを見る：2本のアニメーション。①「クリアランスとは」は、血液を10 mLの箱に見立て、「実際の見え方（どの箱も少しずつ減る）」と「クリアランスの見え方（一部の箱が完全にきれいになる）」を切り替えて、同じ量が抜けていることを見せます。濃度を半分にすると、クリアランスは同じでも抜ける量が半分になります。②「拡散と対流」は膜をはさんだ粒の動きの模式図で、透析液を止める・並流にする・濾過を加えると、血液出口に残る割合がどう変わるかを見られます。
   - 🧪 シナリオ・問題：シナリオ6本と、しくみを問う問題5問。ボタンを押すとシミュレーター画面に移って条件がセットされます。
   - 💡 豆知識・解説：拡散と対流、ふるい係数、前希釈と後希釈、濾過率は分母で変わる（全血・血漿・血漿水）、透析液の取り分、内部濾過、各方式の利点と制約、クリアランスと血中濃度の違い、α1-MG、このモデルについて。
2. **3方式を同じ仮想膜で横並びに比較**
   - HD・前希釈HDF・後希釈HDFを常に同じ条件で並べ、尿素とβ2-MGの推定クリアランスを表示します。HDの値には内部濾過・逆濾過を含めていない旨を、グラフのすぐ下に表示しています。
3. **前希釈と後希釈の換算**
   - 「このモデルで、β2-MGの瞬間クリアランスが前希釈と等しくなる後希釈の補充速度」を表示します（初期条件では前希釈200 mL/min ≒ 後希釈 約65 mL/min）。換算した後希釈が濾過率30%を超えるときは「比較範囲内に同等条件なし」と表示します。この比はこの仮想膜・条件でのモデル上の値で、実測で確認された比ではありません。
4. **後希釈の濾過率メーター**
   - 濾過率＝（後希釈の補充＋除水）÷ 血流量。小数1桁で表示し、25%から注意色にします。この教材では30%を比較の境界とし、超える条件は「参考値・範囲外」として棒を薄く表示します（換算には使いません）。血漿流量基準との違いは解説タブで説明しています。
5. **計算が成り立たない条件は描かない**
   - 膜に入る透析液が0になる条件や、濾過量が血漿水を超える条件では棒を描かず、理由を表示します。
6. **日英バイリンガルUI (`JP / EN`)**
   - 瞬時に切り替え可能。シナリオ・問題・豆知識もすべて日英で用意しています。

---

## 計算モデル（概要）

- 拡散：向流のMichaels式（Qin = QD′ のときは極限値）
- 拡散＋対流：`K = Kd + S × Quf × (1 − Kd / Qin)`（拡散で先に除かれた分を対流で二重に数えない近似）
- 前希釈：薄まった血液（Qin = Qe + Qs）で計算し、`Qe / (Qe + Qs)` を掛けて患者側に換算
- 溶質が溶けている水：尿素は全血水（赤血球内の水を含む）、β2-MGは血漿水
- オンラインHDF：膜に入る透析液 = 総供給流量 − 補充速度
- 仮の膜パラメータ（2.1 m²）：尿素 KoA 1100 mL/min・S 1.0、β2-MG KoA 50 mL/min・S 0.8。KoAは膜面積に比例（同じ膜で面積だけ変えたとみなす）
- α1-MGは膜による差が大きく代表値を置けないため、第1版では計算せず解説のみ

## 類似のツール

HDとHDF（前希釈・後希釈）の溶質クリアランスを同じ画面で比べる公開ツールは、調べた範囲では見つかりませんでした。目的の異なる関連ツールとして次のものがあります。

- [Stanford stdKt/V Calculator](https://medcalculators.stanford.edu/dialysis)：週3回HDの処方から標準化Kt/Vを推定する計算ツール（HDF には適用されないと明記されています）
- 持続的腎代替療法（CRRT）の透析量計算ツール：CVVHD・CVVHDFの設定から尿素クリアランスや透析量を推定するもの（例：[intensivecarenetwork.com の CVVHD calculator](https://intensivecarenetwork.com/?p=67)）

## 参考・関連シミュレーター
- **圧と濾過（対になる教材）:** [動かしてわかるTMP](https://github.com/kariagepompadour/hemodialysis-tmp-simulator)（[公開デモ](https://kariagepompadour.github.io/hemodialysis-tmp-simulator/)）
- **回路組み・プライミング:** [hemodialysis-setup-simulator](https://github.com/kariagepompadour/hemodialysis-setup-simulator)（[公開デモ](https://kariagepompadour.github.io/hemodialysis-setup-simulator/)）
- **返血・抜針・止血:** [hemodialysis-blood-return-simulator](https://github.com/kariagepompadour/hemodialysis-blood-return-simulator)（[公開デモ](https://kariagepompadour.github.io/hemodialysis-blood-return-simulator/)）
- **同じ「動かしてわかる」シリーズの教材:** [動かしてわかる心電図 (ECG in Motion)](https://github.com/kariagepompadour/ecg-vector-projection)

## 参考文献
- Michaels AS. Operating parameters and performance criteria for hemodialyzers and other membrane-separation devices. *Trans Am Soc Artif Intern Organs.* 1966;12:387–392.
- Tattersall JE, Ward RA; EUDIAL group. Online haemodiafiltration: definition, dose quantification and safety revisited. *Nephrol Dial Transplant.* 2013;28:542–550.
- [UK Kidney Association, Haemodialysis guideline, Appendix C](https://guidelines.ukkidney.org/haemodialysis/appendices/appendix%20c/)

---

## ライセンス・開発者
- **License:** MIT License — Copyright (c) 2026 Kariage POMPADOUR Entertainment Corporation
- **Developed by:** KARIAGEPOMPADOUR
