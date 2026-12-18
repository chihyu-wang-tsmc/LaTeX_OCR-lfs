# LaTeX_OCR-lfs（LaTeX_OCR，Git LFS 單檔版）

Hugging Face 資料集 [linxy/LaTeX_OCR](https://huggingface.co/datasets/linxy/LaTeX_OCR) 的完整複本，整份打包成**一個檔案** `LaTeX_OCR.tar`（1,110,036,480 bytes），用 [Git LFS](https://git-lfs.com/) 儲存。

同一份資料另有不用 Git LFS 的版本，切成 49 MiB 分割檔放在 3 個 repo：[LaTeX_OCR-part1](https://github.com/chihyu-wang-tsmc/LaTeX_OCR-part1)、[part2](https://github.com/chihyu-wang-tsmc/LaTeX_OCR-part2)、[part3](https://github.com/chihyu-wang-tsmc/LaTeX_OCR-part3)。兩個版本解開後的檔案完全相同，挑一個下載就好。

## 資料集

| 項目 | 說明 |
|---|---|
| 內容 | 公式圖片轉 LaTeX |
| 訓練步驟 | ⑤ SFT |
| 規模 | 94,236 筆 |
| 用到的訓練框架 | ms-swift、Unsloth |
| 授權 | Apache-2.0 |

授權是 2026-12-17 從資料集頁面查的。原作者的說明和引用方式在 tar 裡的 `LaTeX_OCR/README.md`（Hugging Face 上的 dataset card，原樣保留）。

## 來源

[linxy/LaTeX_OCR](https://huggingface.co/datasets/linxy/LaTeX_OCR)，revision `e4167ee052306f9fa006ea6703161956f8af9f6e`，2026-12-18 下載，16 個檔案，內容沒有修改。每個檔案都核對過：Git LFS 檔案的 SHA-256、其他小檔案的 git blob SHA-1，都和 Hugging Face 公布的值相同。打包後又解開比對一次，16 個檔案全部一致。

沒有收錄 Hugging Face 的 `.gitattributes`（Hugging Face 端的 Git LFS 設定）。

## 內容

`LaTeX_OCR.tar` 是沒有壓縮的 tar（parquet 本身已經壓縮過，再壓也縮不了多少），解開後是 `LaTeX_OCR/`：

| 子資料夾 | 內容 |
|---|---|
| `full/` | 完整資料，train／validation／test 三個 parquet |
| `small/` | 小型子集 |
| `synthetic_handwrite/` | 合成手寫公式 |
| `human_handwrite/` | 人工手寫公式 |
| `human_handwrite_print/` | 人工手寫公式的印刷體版本 |
| `README.md` | 原作者的 dataset card |

repo 裡另外有：

- `MANIFEST.tsv`：tar 裡每個檔案的路徑、大小、SHA-256、核對方式和 Hugging Face 下載網址（`stored_as` 欄位是分割檔版本的存放位置，這個 repo 不適用）。
- `SHA256SUMS`：`LaTeX_OCR.tar` 的 SHA-256。

## 還原

需要先安裝 Git LFS 並執行一次 `git lfs install`，否則 clone 下來的 `LaTeX_OCR.tar` 只會是一百多 bytes 的指標檔。

```bash
git lfs install
git clone https://github.com/chihyu-wang-tsmc/LaTeX_OCR-lfs.git
cd LaTeX_OCR-lfs
sha256sum -c SHA256SUMS
tar -xf LaTeX_OCR.tar          # 產生 LaTeX_OCR/
```

解開後可以用 `datasets.load_dataset("./LaTeX_OCR", "full")` 讀，或直接讀裡面的 parquet。
