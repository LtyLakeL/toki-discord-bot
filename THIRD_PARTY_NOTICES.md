# 第三方軟體授權

本清單對應 [Toki 0.63.0-release Windows 發行版](https://github.com/LtyLakeL/toki-discord-bot/releases/tag/v0.63.0-release) 的實際封裝。也可下載[完整授權 ZIP](https://github.com/LtyLakeL/toki-discord-bot/releases/download/v0.63.0-release/Toki-0.63.0-release-Licenses.zip)。

本發行包的 Toki 自有內容採用 [PolyForm Noncommercial 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0)。第三方軟體依各自的授權提供。授權全文及權利人聲明收錄於 [Licenses](Licenses/)。

## Qt 和 Qt for Python

Toki 以 GNU LGPL 第 3 版的條件使用隨附的 Qt 6.10.1、PySide6 6.10.1 及 Shiboken6 6.10.1。完整授權見 [LGPL 3.0](Licenses/Native/LGPL-3.0.txt) 與 [GPL 3.0](Licenses/Native/GPL-3.0.txt)。

這些元件的對應原始碼可免費由下列位置取得。

- [Qt 6.10.1 原始碼](https://download.qt.io/official_releases/qt/6.10/6.10.1/single/qt-everywhere-src-6.10.1.tar.xz)
- [PySide6 和 Shiboken6 6.10.1 原始碼](https://download.qt.io/official_releases/QtForPython/pyside6/PySide6-6.10.1-src/pyside-setup-everywhere-src-6.10.1.tar.xz)
- [Qt 所使用的第三方程式碼與授權](https://doc.qt.io/qt-6.10/licenses-used-in-qt.html)
- [Qt for Python 原始碼建置說明](https://doc.qt.io/qtforpython-6.10/building_from_source/index.html)

### 替換隨附的 Qt 元件

1. 結束 Toki，並備份安裝目錄中與 Toki 執行檔同層的 `_internal` 資料夾。
2. 用相同 Windows 架構及相容的 Qt、CPython ABI 建置修改過的元件。封裝使用 Windows x64、Qt 6.10.1 與 CPython 3.12.10。Qt 外掛須與替換的 Qt DLL 相容。
3. 將替換檔複製到相同相對路徑。Qt DLL、PySide6 擴充模組與 Python 檔在 `_internal/PySide6`，Qt 外掛在它的 `plugins` 子資料夾，Shiboken6 在 `_internal/shiboken6`。
4. 再次執行安裝目錄內的 Toki。載入失敗時可由備份還原原檔。

你可依 LGPL 第 3 版修改、替換這些元件，也可為偵錯修改過的元件進行該授權所允許的逆向工程。

## Python 與 Windows 元件

- [CPython 3.12.10](https://www.python.org/downloads/source/) 依 [Python Software Foundation 授權與 Windows 版附帶條件](Licenses/Native/Python-Windows-LICENSE.txt) 提供。
- [OpenSSL 3.0.16](https://www.openssl-library.org/source/license/) 依 [Apache 2.0](Licenses/Native/OpenSSL-LICENSE.txt) 提供，請見 [OpenSSL 致謝](Licenses/Native/OpenSSL-ACKNOWLEDGEMENTS.txt)。
- Windows 安裝版使用系統已安裝的 [Microsoft Visual C++ x64 執行階段](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist/)。需要時可從 Microsoft 下載安裝。Windows 版的 Microsoft 可散布程式碼適用 [Microsoft 的條件](https://learn.microsoft.com/en-us/cpp/windows/redistributing-visual-cpp-files)。
- Windows 封裝使用 [PyInstaller 啟動程式及其散布例外](https://pyinstaller.org/en/stable/license.html)。
- Windows 安裝程式使用 [NSIS 3.11](https://sourceforge.net/projects/nsis/files/NSIS%203/3.11/)。[NSIS 授權檔](Licenses/NSIS.txt)隨安裝包提供。

## 其他隨附程式

視覺處理輔助程式的第三方聲明收錄於 [原生與輔助元件授權目錄](Licenses/Native/)。

- 姿勢與手部關節估算使用 [IDEA-Research DWPose](https://github.com/IDEA-Research/DWPose/tree/d1d465662312911017d76ad05380dc0cb69a1e3d) 的推論程式。Toki 調整了人物框、骨架繪製和手部信心檢查。作者聲明、MMPose 致謝及 Apache 2.0 全文見 [DWPOSE-NOTICE.txt](Licenses/Native/DWPOSE-NOTICE.txt)。
- 人體偵測、姿勢備援和線稿處理分別取自 [OpenCV Zoo](https://github.com/opencv/opencv_zoo/tree/47534e27c9851bb1128ccc0102f1145e27f23f98) 與 [controlnet_aux](https://github.com/huggingface/controlnet_aux/tree/b1aac318b15c4e65a21bc516dc236ad4bf593d46)。請參閱[修改與來源說明](Licenses/Native/control-preprocessors-NOTICE.md)及 [Apache 2.0 授權](Licenses/Native/control-preprocessors-LICENSE.txt)。
- 圖片控制程式參照 [VideoX-Fun 的 Qwen-Image 2.1 控制分支](https://github.com/aigc-apps/VideoX-Fun/blob/4b7b640/videox_fun/models/qwenimage21_transformer2d_control.py)，以 [Diffusers](Licenses/Native/diffusers-LICENSE.txt) 實作。Toki 在載入時量化控制權重。
- 動態網頁爬蟲使用 Playwright 與 Chromium。這兩個元件由 Toki 在啟用爬蟲與網路搜尋時另行下載安裝。
- 安裝包不含模型權重。啟用相關功能時，設定程式會分開下載 [DWPose](https://huggingface.co/yzd-v/DWPose/tree/1a7144101628d69ee7a3768d1ee3a094070dc388) 與 [Qwen-Image 2.1 Fun ControlNet-Union](https://huggingface.co/alibaba-pai/Qwen-Image-2.1-Fun-Controlnet-Union/tree/8a4702014d4dabb5f896fcba917e2ee0a961465f)，模型各自適用其上游條款。
- 影片音軌比對使用 LAION 的 [CLAP HTSAT fused](https://huggingface.co/laion/clap-htsat-fused/tree/365dea6ef167def6676140ed93bbc43f84dabb28)，模型依 [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0) 授權。設定程式會另行下載約 617 MB 的模型與設定檔。

下表依發行包內實際封裝的 Python 套件列出版本、授權與下載原始碼的位置。取用對應原始碼時，可在各版本的 **Download files** 下載 **Source Distribution**。MPL 元件包括 certifi 與 tqdm，對應原始碼版本亦列於表內。

| Python 套件 | 版本 | 授權 | 授權檔與來源 |
| --- | --- | --- | --- |
| aiohappyeyeballs | 2.7.1 | PSF-2.0 | [授權檔](Licenses/aiohappyeyeballs-2.7.1) · [原始碼與發行檔](https://pypi.org/project/aiohappyeyeballs/2.7.1/#files) |
| aiohttp | 3.14.3 | Apache-2.0 AND MIT | [授權檔](Licenses/aiohttp-3.14.3) · [原始碼與發行檔](https://pypi.org/project/aiohttp/3.14.3/#files) |
| aiosignal | 1.4.0 | Apache 2.0 | [授權檔](Licenses/aiosignal-1.4.0) · [原始碼與發行檔](https://pypi.org/project/aiosignal/1.4.0/#files) |
| annotated-types | 0.8.0 | MIT | [授權檔](Licenses/annotated-types-0.8.0) · [原始碼與發行檔](https://pypi.org/project/annotated-types/0.8.0/#files) |
| anyio | 4.16.0 | MIT | [授權檔](Licenses/anyio-4.16.0) · [原始碼與發行檔](https://pypi.org/project/anyio/4.16.0/#files) |
| attrs | 26.1.0 | MIT | [授權檔](Licenses/attrs-26.1.0) · [原始碼與發行檔](https://pypi.org/project/attrs/26.1.0/#files) |
| beautifulsoup4 | 4.14.2 | MIT License | [授權檔](Licenses/beautifulsoup4-4.14.2) · [原始碼與發行檔](https://pypi.org/project/beautifulsoup4/4.14.2/#files) |
| certifi | 2026.11.20 | MPL-2.0 | [授權檔](Licenses/certifi-2026.11.20) · [原始碼與發行檔](https://pypi.org/project/certifi/2026.11.20/#files) |
| cffi | 2.1.1 | MIT-0 | [授權檔](Licenses/cffi-2.1.1) · [原始碼與發行檔](https://pypi.org/project/cffi/2.1.1/#files) |
| charset-normalizer | 3.5.3 | MIT | [授權檔](Licenses/charset-normalizer-3.5.3) · [原始碼與發行檔](https://pypi.org/project/charset-normalizer/3.5.3/#files) |
| colorama | 0.4.6 | BSD License | [授權檔](Licenses/colorama-0.4.6) · [原始碼與發行檔](https://pypi.org/project/colorama/0.4.6/#files) |
| courlan | 1.5.0 | Apache-2.0 | [授權檔](Licenses/courlan-1.5.0) · [原始碼與發行檔](https://pypi.org/project/courlan/1.5.0/#files) |
| cryptography | 50.0.1 | Apache-2.0 OR BSD-3-Clause | [授權檔](Licenses/cryptography-50.0.1) · [原始碼與發行檔](https://pypi.org/project/cryptography/50.0.1/#files) |
| dateparser | 1.5.1 | BSD-3-Clause | [授權檔](Licenses/dateparser-1.5.1) · [原始碼與發行檔](https://pypi.org/project/dateparser/1.5.1/#files) |
| ddgs | 9.16.0 | MIT | [授權檔](Licenses/ddgs-9.16.0) · [原始碼與發行檔](https://pypi.org/project/ddgs/9.16.0/#files) |
| discord.py | 2.6.4 | MIT License | [授權檔](Licenses/discord-py-2.6.4) · [原始碼與發行檔](https://pypi.org/project/discord-py/2.6.4/#files) |
| et_xmlfile | 2.0.0 | MIT | [授權檔](Licenses/et-xmlfile-2.0.0) · [原始碼與發行檔](https://pypi.org/project/et-xmlfile/2.0.0/#files) |
| frozenlist | 1.8.0 | Apache-2.0 | [授權檔](Licenses/frozenlist-1.8.0) · [原始碼與發行檔](https://pypi.org/project/frozenlist/1.8.0/#files) |
| htmldate | 1.11.0 | Apache-2.0 | [授權檔](Licenses/htmldate-1.11.0) · [原始碼與發行檔](https://pypi.org/project/htmldate/1.11.0/#files) |
| idna | 3.21 | BSD-3-Clause | [授權檔](Licenses/idna-3.21) · [原始碼與發行檔](https://pypi.org/project/idna/3.21/#files) |
| jusText | 5.0.0 | BSD-2-Clause | [授權檔](Licenses/justext-5.0.0) · [原始碼與發行檔](https://pypi.org/project/justext/5.0.0/#files) |
| logfire-api | 6.2.0 | MIT | [授權檔](Licenses/logfire-api-6.2.0) · [原始碼與發行檔](https://pypi.org/project/logfire-api/6.2.0/#files) |
| lxml | 6.2.1 | BSD-3-Clause | [授權檔](Licenses/lxml-6.2.1) · [原始碼與發行檔](https://pypi.org/project/lxml/6.2.1/#files) |
| lxml_html_clean | 0.4.7 | BSD-3-Clause | [授權檔](Licenses/lxml-html-clean-0.4.7) · [原始碼與發行檔](https://pypi.org/project/lxml-html-clean/0.4.7/#files) |
| multidict | 6.9.1 | Apache License 2.0 | [授權檔](Licenses/multidict-6.9.1) · [原始碼與發行檔](https://pypi.org/project/multidict/6.9.1/#files) |
| numpy | 2.5.3 | BSD-3-Clause AND 0BSD AND MIT AND Zlib AND CC0-1.0 | [授權檔](Licenses/numpy-2.5.3) · [原始碼與發行檔](https://pypi.org/project/numpy/2.5.3/#files) |
| openpyxl | 3.1.5 | MIT | [授權檔](Licenses/openpyxl-3.1.5) · [原始碼與發行檔](https://pypi.org/project/openpyxl/3.1.5/#files) |
| packaging | 26.4 | Apache-2.0 OR BSD-2-Clause | [授權檔](Licenses/packaging-26.4) · [原始碼與發行檔](https://pypi.org/project/packaging/26.4/#files) |
| pdfminer.six | 20251230 | MIT | [授權檔](Licenses/pdfminer-six-20251230) · [原始碼與發行檔](https://pypi.org/project/pdfminer-six/20251230/#files) |
| pillow | 11.3.0 | MIT-CMU | [授權檔](Licenses/pillow-11.3.0) · [原始碼與發行檔](https://pypi.org/project/pillow/11.3.0/#files) |
| primp | 2.0.2 | MIT License | [授權檔](Licenses/primp-2.0.2) · [原始碼與發行檔](https://pypi.org/project/primp/2.0.2/#files) |
| propcache | 0.5.4 | Apache-2.0 | [授權檔](Licenses/propcache-0.5.4) · [原始碼與發行檔](https://pypi.org/project/propcache/0.5.4/#files) |
| psutil | 7.1.0 | BSD-3-Clause | [授權檔](Licenses/psutil-7.1.0) · [原始碼與發行檔](https://pypi.org/project/psutil/7.1.0/#files) |
| pydantic | 2.14.4 | MIT | [授權檔](Licenses/pydantic-2.14.4) · [原始碼與發行檔](https://pypi.org/project/pydantic/2.14.4/#files) |
| pydantic_core | 2.50.5 | MIT | [授權檔](Licenses/pydantic-core-2.50.5) · [原始碼與發行檔](https://pypi.org/project/pydantic-core/2.50.5/#files) |
| pydantic-graph | 2.79.0 | MIT | [授權檔](Licenses/pydantic-graph-2.79.0) · [原始碼與發行檔](https://pypi.org/project/pydantic-graph/2.79.0/#files) |
| pypdf | 6.1.1 | BSD-3-Clause | [授權檔](Licenses/pypdf-6.1.1) · [原始碼與發行檔](https://pypi.org/project/pypdf/6.1.1/#files) |
| pypdfium2 | 5.15.2 | BSD-3-Clause, Apache-2.0, dependency licenses | [授權檔](Licenses/pypdfium2-5.15.2) · [原始碼與發行檔](https://pypi.org/project/pypdfium2/5.15.2/#files) |
| python-dateutil | 4.0.0 | BSD-3-Clause | [授權檔](Licenses/python-dateutil-4.0.0) · [原始碼與發行檔](https://pypi.org/project/python-dateutil/4.0.0/#files) |
| python-docx | 1.2.0 | MIT | [授權檔](Licenses/python-docx-1.2.0) · [原始碼與發行檔](https://pypi.org/project/python-docx/1.2.0/#files) |
| pytz | 2026.6 | MIT | [授權檔](Licenses/pytz-2026.6) · [原始碼與發行檔](https://pypi.org/project/pytz/2026.6/#files) |
| PyYAML | 6.0.3 | MIT | [授權檔](Licenses/pyyaml-6.0.3) · [原始碼與發行檔](https://pypi.org/project/pyyaml/6.0.3/#files) |
| regex | 2026.12.8 | Apache-2.0 AND CNRI-Python | [授權檔](Licenses/regex-2026.12.8) · [原始碼與發行檔](https://pypi.org/project/regex/2026.12.8/#files) |
| setuptools | 84.2.1 | MIT | [授權檔](Licenses/setuptools-84.2.1) · [原始碼與發行檔](https://pypi.org/project/setuptools/84.2.1/#files) |
| soupsieve | 4.1.4 | MIT | [授權檔](Licenses/soupsieve-4.1.4) · [原始碼與發行檔](https://pypi.org/project/soupsieve/4.1.4/#files) |
| tqdm | 4.70.1 | MPL-2.0 AND MIT | [授權檔](Licenses/tqdm-4.70.1) · [原始碼與發行檔](https://pypi.org/project/tqdm/4.70.1/#files) |
| trafilatura | 2.3.1 | Apache-2.0 | [授權檔](Licenses/trafilatura-2.3.1) · [原始碼與發行檔](https://pypi.org/project/trafilatura/2.3.1/#files) |
| truststore | 0.10.5 | MIT | [授權檔](Licenses/truststore-0.10.5) · [原始碼與發行檔](https://pypi.org/project/truststore/0.10.5/#files) |
| typing_extensions | 4.16.0 | PSF-2.0 | [授權檔](Licenses/typing-extensions-4.16.0) · [原始碼與發行檔](https://pypi.org/project/typing-extensions/4.16.0/#files) |
| typing-inspection | 0.4.5 | MIT | [授權檔](Licenses/typing-inspection-0.4.5) · [原始碼與發行檔](https://pypi.org/project/typing-inspection/0.4.5/#files) |
| tzdata | 2026.4 | Apache-2.0 | [授權檔](Licenses/tzdata-2026.4) · [原始碼與發行檔](https://pypi.org/project/tzdata/2026.4/#files) |
| tzlocal | 5.4.5 | MIT | [授權檔](Licenses/tzlocal-5.4.5) · [原始碼與發行檔](https://pypi.org/project/tzlocal/5.4.5/#files) |
| urllib3 | 2.8.0 | MIT | [授權檔](Licenses/urllib3-2.8.0) · [原始碼與發行檔](https://pypi.org/project/urllib3/2.8.0/#files) |
| usearch | 2.26.2 | Apache-2.0 | [授權檔](Licenses/usearch-2.26.2) · [原始碼與發行檔](https://pypi.org/project/usearch/2.26.2/#files) |
| wheel | 0.48.0 | MIT | [授權檔](Licenses/wheel-0.48.0) · [原始碼與發行檔](https://pypi.org/project/wheel/0.48.0/#files) |
| yarl | 1.25.1 | Apache-2.0 | [授權檔](Licenses/yarl-1.25.1) · [原始碼與發行檔](https://pypi.org/project/yarl/1.25.1/#files) |
