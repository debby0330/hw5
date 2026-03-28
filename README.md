# ARIA v3.0 — 全自動區域受災衝擊評估系統（動態監測版）

## 專案說明

本專案整合 W3 避難所河川風險、W4 地形坡度分析（花蓮＋宜蘭）與 2025 年鳳凰颱風即時雨量資料，建構可互動的動態風險監測儀表板。

**分析目標**：花蓮縣、宜蘭縣  
**情境快照**：2025/11/11 18:50（蘇澳站巔峰時刻，時雨量 130.5mm）

---

## 繳交內容

| 檔案 | 說明 |
|------|------|
| `ARIA_v3.ipynb` | 完整分析 Notebook（含執行結果） |
| `ARIA_v3_Fungwong.html` | Folium 互動地圖 |
| `README.md` | 本文件，含 AI 診斷日誌 |

---

## 資料來源

| 資料 | 來源 | 說明 |
|------|------|------|
| 避難所風險 | `shelter_risk_audit.json` | W3 產出，河川距離分級（全台 5,859 筆） |
| 地形風險 | `terrain_risk_hualien.json` + `terrain_risk_yilan.json` | W4 補算，花蓮 198 筆 / 宜蘭 247 筆 |
| 雨量快照 | `fungwong_202511.json` | CoLife 歷史資料庫，1,256 站 |
| 行政界線 | `TOWN_MOI_1140318.shx` | 國土測繪中心鄉鎮市區界 |

> **W4 地形資料補充說明**：原 W4 作業以北部縣市（台北、新北、桃園、基隆）為分析範疇，花蓮／宜蘭當時未納入。本次 W5 作業補算花蓮＋宜蘭兩縣市的 DEM 地形分析，產出 `terrain_risk_hualien.json` 與 `terrain_risk_yilan.json`，供 ARIA v3.0 動態風險分級使用。

---

## 環境設定

### 安裝套件

```bash
pip install geopandas folium python-dotenv branca requests google-generativeai
```

### `.env` 設定

在專案根目錄建立 `.env`：

```
APP_MODE=SIMULATION
CWA_API_KEY=your-key-here
SIMULATION_DATA=data/scenarios/fungwong_202511.json
TARGET_COUNTY=花蓮縣,宜蘭縣
RAIN_CRITICAL=80
RAIN_URGENT=40
BUFFER_M=5000
GEMINI_API_KEY=your-gemini-key-here
```

> ⚠️ `.env` 已加入 `.gitignore`，API key 不會出現在 GitHub repo 中。

---

## AI 診斷日誌

### 問題一：sjoin 結果為空（CRS 未對齊）

**症狀**：執行 `gpd.sjoin()` 後結果為 0 筆，但明明兩個圖層都有資料。

**根因**：避難所 GeoDataFrame 和雨量站 buffer GeoDataFrame 的 CRS 不一致。GeoDataFrame 在 `set_geometry()` 後 CRS 資訊有時不會自動繼承，導致 sjoin 內部座標無法正確比對，結果靜默回傳空集合而不報錯——這是最難察覺的 GIS 錯誤。

**解法**：在 sjoin 前加入強制 assert 防呆：

```python
assert str(shelter_3826.crs) == str(rain_buf.crs), \
    f"CRS MISMATCH! shelter={shelter_3826.crs}, rain={rain_buf.crs}"
```

確認兩邊都是 `EPSG:3826` 後，sjoin 才能正確執行。

---

### 問題二：CWA API 回傳 -998 導致地圖顏色異常

**症狀**：Folium 地圖上部分 CircleMarker 顯示異常大的紅色圓圈，雨量顯示為 -998mm。

**根因**：CWA 雨量站用 `-998` 表示「感測器無資料」，若不過濾直接帶入顏色分級函式，`-998` 會被當成極端負值，觸發異常的視覺效果。

**解法**：在 `normalize_cwa_json()` 中過濾所有 `-998` 值：

```python
df = df[df['rain_1hr'] != -998.0].reset_index(drop=True)
```

過濾後站數從 1,256 筆降至有效數值筆數，地圖顯示恢復正常。

---

### 問題三：Folium 座標順序填反

**症狀**：避難所和雨量站 Marker 全部跑到非洲西岸（經緯度互換的位置）。

**根因**：Folium 所有座標參數（`location`、HeatMap 資料點）都必須是 `[latitude, longitude]` 順序，與 GeoDataFrame 的 geometry `(longitude, latitude)` 順序相反。直接從 geometry 取值傳入 Folium 會導致經緯度對調。

**解法**：統一改用 DataFrame 的 `lat`、`lon` 欄位傳入 Folium，不從 geometry 取值：

```python
# ✅ 正確
folium.Marker(location=[row['lat'], row['lon']])

# ❌ 錯誤
folium.Marker(location=[row.geometry.x, row.geometry.y])
```

---

### 問題四：宜蘭 DEM 的 HDR 格式異常（W4 補算遭遇）

**症狀**：`rasterio` 讀取宜蘭分幅 GRD 時拋出 `CPLE_AppDefinedError: Ungridded dataset: Y spacing was 20.000000. Expected 100.000000`。

**根因**：內政部這批宜蘭 LiDAR DEM 的 `.hdr` 檔案由舊版工具產生，HDR 內宣告 `CELLSIZE=100`（100m），但實際二進位資料是 20m 解析度。rasterio 讀取時做格式驗證，發現宣告值與實際資料不符直接拒絕讀取。此外，該 HDR 為 Big5 編碼的混合二進位格式，無法直接用文字編輯器修改。

**解法**：放棄讓 rasterio 讀 GRD，改用 numpy 直接讀取二進位資料，從 HDR 只取座標資訊（xllcorner、yllcorner），nrows/ncols 從檔案大小反推（`檔案大小 / 4 bytes = pixel 數`），再自行建立 affine transform 後寫出標準 GeoTIFF，讓後續流程完全不需接觸原始 GRD 格式。

---

### 問題五：Gemini API 429 Rate Limit（Bonus）

**症狀**：呼叫 Gemini API 時持續收到 `429 TooManyRequests`，錯誤訊息顯示 `limit: 0`。

**根因**：Google AI Studio 免費 tier 對每個模型有每分鐘請求數（RPM）上限，在測試不同模型名稱的過程中（`gemini-pro` → `gemini-1.5-flash` → `gemini-2.0-flash`）累積了多次 404 和 429 錯誤，耗盡當分鐘額度。

**解法**：程式碼已加入自動 retry 機制，遇到 429 等待 30 秒後重試，每次成功請求後間隔 5 秒。實際執行需在 rate limit 重置後方可完整運行。模型最終確認使用 `gemini-2.0-flash-lite`（透過 `genai.list_models()` 查詢當前帳號可用模型列表後選定）。

---

## 動態風險分級邏輯

| 等級 | 條件 | 說明 |
|------|------|------|
| 🔴 CRITICAL | 時雨量 > 80mm/hr | 不論地形風險，立即疏散 |
| 🟠 URGENT | 時雨量 > 40mm/hr 且 terrain_risk = HIGH | 高雨量＋高地形風險，複合威脅 |
| 🟡 WARNING | 時雨量 > 40mm/hr 或 terrain_risk = HIGH | 單一風險因子超標 |
| 🟢 SAFE | 其餘 | 持續監測 |

---

## 技術備註

- **CRS 三重確認**：雨量站分析用 EPSG:3826（公尺制），Folium 視覺化用 EPSG:4326
- **Buffer 單位**：EPSG:3826 下 `buffer(5000)` = 5km；EPSG:4326 下同樣指令 = 5000 度（地球半圈），務必先轉 CRS
- **座標反推**：花蓮 TIF 的 CRS WKT 雖正確描述 TWD97 TM2，但未嵌入 EPSG 代碼，需手動 `write_crs('EPSG:3826')`
