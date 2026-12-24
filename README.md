# yolov8-emotion-recognition
# YOLOv8 面部表情辨識（Google Colab 實作）

本專案使用 **YOLOv8** 與 **OpenCV** 實作面部表情辨識系統，可偵測人臉並辨識 7 種常見情緒（生氣、厭惡、恐懼、開心、難過、驚訝、中性）。整個訓練與測試流程皆於 Google Colab 免費 GPU 環境完成，不需要額外手動下載或上傳資料集。



## 檔案結構說明
| 檔案名稱 | 說明 |
| :--- | :--- |
| `【你的檔名.ipynb】` | Google Colab 完整程式碼筆記本（含安裝、資料準備、訓練與測試） |
| `best.pt` | 訓練完成後驗證表現最佳的 YOLOv8 模型權重 |
| `results.png` | 訓練與驗證過程的損失函數（Loss）與準確率變化曲線 |
| `confusion_matrix_normalized.png` | 各情緒類別預測表現的標準化混淆矩陣 |
| `README.md` | 專案說明文件 |

## 資料集與模型設定
- **資料集**：Hugging Face 公開資料集 `abhilash88/fer2013-enhanced`（程式執行時自動下載並轉換格式）
- **辨識類別（7 類）**：`angry`、`disgust`、`fear`、`happy`、`sad`、`surprise`、`neutral`
- **人臉偵測方式**：OpenCV 內建 Haar Cascade 分類器（`haarcascade_frontalface_default.xml`）
- **使用模型**：`yolov8n-cls.pt`（YOLOv8 輕量級分類模型，遷移學習）
- **訓練參數**：
  - `epochs`: `20`（搭配 `patience=5` 提早停止機制）
  - `imgsz`: `128`
  - `batch`: `64`
  - 硬體環境：Google Colab T4 GPU

## 如何在 Google Colab 執行
1. 點開儲存庫中的 `.ipynb` 檔案，點擊最上方的 **「Open in Colab」** 按鈕。
2. 在 Colab 上方選單選擇：**執行階段 → 變更執行階段類型 → `T4 GPU` → 儲存**。
3. 由上而下依序執行各個程式碼儲存格：
   - **Cell 1**：安裝 `ultralytics`、`datasets` 等套件並確認 GPU 狀態。
   - **Cell 2**：自動下載 FER-2013 資料集並整理為 `train/`、`val/` 資料夾。
   - **Cell 3**：訓練 YOLOv8 模型並輸出評估圖表。
   - **Cell 4**：上傳任意人臉照片進行偵測與情緒辨識測試。
   - **Cell 5**：下載或備份訓練好的 `best.pt` 權重檔。

## 訓練結果

### 訓練曲線
![訓練與驗證曲線](./results.png)

### 混淆矩陣
![標準化混淆矩陣](./confusion_matrix_normalized.png)

> **結果觀察（可選填，交作業很加分）**：【例如：整體最高驗證準確率約 XX%，其中 `happy` 辨識率最高；`fear` 與 `sad` 較容易混淆。】

## 參考資料與使用工具
- [Ultralytics YOLOv8 官方文件](https://docs.ultralytics.com/)
- [Hugging Face - FER-2013 Enhanced 資料集](https://huggingface.co/datasets/abhilash88/fer2013-enhanced)
- OpenCV Haar Cascade 人臉偵測
- 知乎專欄〈使用 YOLOv8 實現面部表情識別〉（概念與流程參考）
