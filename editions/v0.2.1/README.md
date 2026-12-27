# 《眼科一家言》上下卷（安田敬，千葉大學附屬圖書館亥鼻分館，國書 300055620） / Ganka ikkagen — Eye Anatomy and Case Histories in an Edo-period Japanese Ophthalmology Manuscript

**0.2.1 定點補校**　[補校表](ERRATA.md)　·　[逐項紀錄](errata.json)　·　[前版](https://doi.org/10.5281/zenodo.25431350)

本版由 AI 參照原圖補校 2 處。前版裁定保留在原校訂紀錄，請併讀補校表。未經真人全文複核。

This release updates the locations listed in the errata after targeted AI image review. The previous review history is preserved. No human verification has been performed.

《眼科一家言》是日本江戶時代的漢文眼科著作。安田敬記述上田氏的診療見聞，從眼球構造談到不同病人的眼疾與就診經過。千葉大學這部寫本收上下兩卷，卷前有〈眼球略說〉和六幅插圖。讀者可將圖說與醫案對讀，追查當時醫者如何描述視力、眼部形態和病程。

全冊 66 幅均可定位原圖，提供逐欄本、漢文閱讀本、TXT、JSON、TSV、TEI XML 與 PDF。兩份 AI 讀稿回圖後另作定點補校，未經人工審定。疑讀另標，未經人工全文校訂。

Ganka ikkagen records eye care in Edo Japan through accounts of individual patients. Yasuda describes the work of his teacher Ueda. In this manuscript at Chiba University, a discussion of eye anatomy and six drawings precede the two main sections. The diagrams and cases can be read together to study the vocabulary of vision and ocular disease.

All 66 frames link to their images. The release includes column and reading editions in TXT, JSON, TSV, TEI XML and PDF. Two independent AI readings checked against the image, with a decision log. Doubtful readings are marked. No full human collation.

**v0.2.1** · [本版 GitHub](https://github.com/poplolioi11/chiba-300055620-ganka-ikkagen/releases/tag/v0.2.1) · [系列 DOI](https://doi.org/10.5281/zenodo.25431047) · [書誌](https://kokusho.nijl.ac.jp/biblio/300055620) · [IIIF](https://kokusho.nijl.ac.jp/biblio/300055620/manifest) · [GitHub](https://github.com/poplolioi11/chiba-300055620-ganka-ikkagen)

## 閱讀與查證 · Reading and verification



[閱讀 PDF](reading.pdf)　[純文字](reading.txt)　[逐欄本](columns.txt)　[原圖索引](frames.tsv)

- 004 為扉頁，005 至 013 右為序與自序。013 左起〈眼球略說〉，015 左至 018 右可見六幅圖。閱讀時可按 PDF 每頁右上角的原圖連結比對。
- 018 左起卷上，035 右卷上終，左起卷下。062 右卷下終，左接後序，至 064 右。書上的朱筆線與印記請另查幅註，不當作正文連讀。

〖 〗表示暫讀，□ 表示未辨。逐欄本以〔 〕標記小字、訓點，以｜分隔雙行。閱讀本以圓括號保留部分行邊補字，略去旁訓與返點，保留原見句讀，未加現代標點。 共 1099 個轉錄單位。例「006R01」是第六幅右面第一欄。各面從右向左。PDF 旁列段首欄號，分段只供檢索。原以「｜」標示的雙行小字按右、左順序合讀，置圓括號內。細部請核對逐欄本及原圖。

For the anatomical drawings follow the source links for frames 015–018. The upper volume starts at 018 L and the lower at 035 L. The postface begins at 062 L.

- [版面索引](regions.tsv) 列各幅的圖像區域。x、y 自左上起算，w、h 為寬及高，按 view_width、view_height 與原圖尺寸的比例換算。observed_index 為獨立版面觀察順序。邊界是估計值。
- The region index gives estimated rectangles in pixels on scaled views. It does not supply individual character coordinates.
- [small-text.tsv](small-text.tsv) 列 5700 段小字及訓讀標記。start、end 以逐欄原字串 Unicode 碼位從零起算，含括號，終點不含。depth 1 為最外層，2 為其內的註記。欄內位置與讀序不推定為單字座標。獨立於括號外的返點仍在逐欄本，可按欄內字元直接定位。

## 檔案與限制 · Files and limitations

- [book.json](book.json) 與 [columns.tsv](columns.tsv) 保存逐欄文字。[book.tei.xml](book.tei.xml) 以 pb 標幅、ab 標欄或項目、hi 標小字、unclear 標暫讀、gap 標未辨。XML 已解析及核對字串，未作專門 TEI schema 認證。
- [uncertainty.tsv](uncertainty.tsv) 索引 75 組行內標記，offset 自欄首第 0 個 Unicode 碼位起，含編輯符號。另見 [annotations.tsv](annotations.tsv) 所列 75 則逐幅說明，兩表可重疊，不可相加為錯字數。
- [frames.tsv](frames.tsv) links each IIIF canvas and the 4800-pixel image used for review. SHA-256 values describe those image bytes. [statistics.json](statistics.json) counts marked spans and notes separately.
- [changes.json](changes.json) 列逐題處理與圖像定位，含保留及待核。起點從零起算，定位字串不含〖〗。 [初錄版](../v0.1.0/README.md)

## Methods

<p>兩份獨立讀稿分別留存，逐欄對圖覆核，保留改讀與未決理由。逐欄本保留可辨句讀、訓點與小字。閱讀本略去旁訓。圖、印章、朱筆和透印另記位置或幅註。</p><p>Two AI readings were preserved separately and checked column by column against the images. Decisions and unresolved readings are documented. The column edition records visible reading marks. The reading edition omits interlinear glosses. An index locates the drawings in the source.</p>

## Notes

<p>千葉大學藏 88434。館目列上田公鼎，國書影像清單作「敬」，卷上署「中備　安田敬定之著」。第 007 幅序署天保壬寅（1842），抄寫年代未定。圖像請循原件連結核對。僅供歷史研究。</p><p>Source DOI 10.20730/300055620, shelfmark 88434. The Chiba catalogue names Ueda, the manifest lists 敬 and the upper volume is signed 安田敬. A preface dates to 1842. The date of this copy is unknown. Source images are linked and excluded from the files. For historical research only.</p>

無人工全文雙校、專家審定或準確率測量。字形以可編碼近似形式表達。影像與私人工作檔未附，未提供完整重跑流程。Independent AI readings may share errors. No expert certification, accuracy estimate or complete reproduction workflow is provided.

## 引用和訂正 · Citation and corrections

曲宸宇（Chen-Yu Chu）整理。Chu, Chen-Yu (2026). *《眼科一家言》上下卷（安田敬，千葉大學附屬圖書館亥鼻分館，國書 300055620） / Ganka ikkagen — Eye Anatomy and Case Histories in an Edo-period Japanese Ophthalmology Manuscript*. v0.2.1. GitHub. https://github.com/poplolioi11/chiba-300055620-ganka-ikkagen/releases/tag/v0.2.1

請透過 [GitHub Issues](https://github.com/poplolioi11/chiba-300055620-ganka-ikkagen/issues) 提供版本、幅欄、現讀、建議讀法與原圖依據。Use the version DOI and column ID to report a correction. See [rights](LICENSE.md).
