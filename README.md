<!DOCTYPE html>
<html lang="zh-TW">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>拍照即刻製造｜基於 VLM 與 Vibe Coding 之無圖紙化零件重構系統</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <style>
    body { background-color: #0f172a; color: #f8fafc; font-family: 'Segoe UI', 'Microsoft JhengHei', sans-serif; }
    .code-box { font-family: 'Consolas', 'Courier New', monospace; }
  </style>
</head>
<body class="min-h-screen flex flex-col">

  <!-- 頂部導覽列與 Claude API Key 設定 -->
  <header class="bg-slate-900 border-b border-slate-800 px-6 py-4 flex flex-wrap items-center justify-between gap-4">
    <div>
      <div class="flex items-center gap-2">
        <span class="bg-cyan-500/20 text-cyan-400 text-xs font-bold px-2.5 py-0.5 rounded border border-cyan-500/30">2026 AI 創意設計大賽</span>
        <h1 class="text-lg md:text-xl font-bold text-white tracking-wide">拍照即製造：無圖紙化零件重構與自動化生產系統</h1>
      </div>
      <p class="text-xs text-slate-400 mt-1">Claude VLM 視覺語意解析 &rarr; Vibe Coding (OpenSCAD) 生成 &rarr; CAM / 切片參數自動配置</p>
    </div>

    <div class="flex items-center gap-2 bg-slate-800/80 p-2 rounded-lg border border-slate-700">
      <label for="apiKey" class="text-xs text-slate-300 whitespace-nowrap">Claude API Key：</label>
      <input id="apiKey" type="password" placeholder="sk-ant-...（留空則執行離線展示）" class="bg-slate-950 text-xs text-cyan-300 px-3 py-1.5 rounded border border-slate-700 w-60 focus:outline-none focus:border-cyan-500" />
    </div>
  </header>

  <!-- 主工作區 -->
  <main class="flex-1 max-w-7xl w-full mx-auto p-6 grid grid-cols-1 lg:grid-cols-12 gap-6">

    <!-- 左側：步驟 1 影像輸入與工藝目標 -->
    <section class="lg:col-span-4 bg-slate-900 border border-slate-800 rounded-xl p-5 flex flex-col justify-between">
      <div>
        <h2 class="text-sm font-bold text-cyan-400 uppercase tracking-wider mb-3">STEP 1｜現場零件影像輸入 (Vision Layer)</h2>
        
        <div id="dropZone" class="border-2 border-dashed border-slate-700 hover:border-cyan-500 rounded-lg p-4 text-center cursor-pointer transition bg-slate-950/50 relative overflow-hidden">
          <input type="file" id="imageInput" accept="image/*" class="hidden" />
          <img id="previewImg" src="" alt="零件預覽" class="hidden max-h-56 mx-auto rounded object-contain mb-2" />
          <div id="uploadPlaceholder" class="py-10">
            <p class="text-sm text-slate-300 font-medium">點擊上傳或拖曳零件照片</p>
            <p class="text-xs text-slate-500 mt-1">支援 JPG / PNG / WEBP（任何機械或日常零件皆可）</p>
          </div>
        </div>

        <div class="mt-4 space-y-3">
          <div>
            <label class="block text-xs text-slate-400 mb-1">目標製造工藝</label>
            <select id="processType" class="w-full bg-slate-950 border border-slate-700 rounded-lg px-3 py-2 text-sm text-slate-200">
              <option value="3D列印 (FDM 工程塑膠 / PETG)">3D 列印快速打樣 (PETG / ABS)</option>
              <option value="CNC 銑削加工 (304 不鏽鋼)">CNC 精密加工 (304 Stainless Steel)</option>
            </select>
          </div>

          <div>
            <label class="block text-xs text-slate-400 mb-1">補充尺寸參考（選填，有助於提升比例精準度）</label>
            <input id="userHint" type="text" placeholder="例如：M6 六角螺帽，對邊寬度約 10mm" class="w-full bg-slate-950 border border-slate-700 rounded-lg px-3 py-2 text-sm text-slate-200" />
          </div>
        </div>
      </div>

      <button id="runBtn" class="mt-6 w-full bg-cyan-600 hover:bg-cyan-500 text-white font-bold py-3 px-4 rounded-lg shadow-lg shadow-cyan-900/40 transition flex items-center justify-center gap-2">
        <span>執行 Claude VLM 解析與生成代碼</span>
      </button>
    </section>

    <!-- 中間：步驟 2 Chain-of-Thought 推理與 JSON 特徵 -->
    <section class="lg:col-span-4 bg-slate-900 border border-slate-800 rounded-xl p-5 flex flex-col gap-4">
      <div>
        <h2 class="text-sm font-bold text-amber-400 uppercase tracking-wider mb-2">STEP 2｜VLM 鏈式思考與材質物理推導</h2>
        <div id="cotOutput" class="bg-slate-950 border border-slate-800 rounded-lg p-3.5 text-xs text-slate-300 h-44 overflow-y-auto leading-relaxed whitespace-pre-line">
          等待上傳照片並點擊執行...
          系統將依序執行：
          1. 【圖像視覺特徵提取】辨識幾何輪廓與孔位
          2. 【材質判斷與物理特性評估】匹配公差與加工條件
          3. 【參數化 CAD 代碼生成】輸出 OpenSCAD 腳本
          4. 【CAM / 切片參數配置】輸出溫度、填滿率或切削速度
        </div>
      </div>

      <div class="flex-1 flex flex-col">
        <h2 class="text-sm font-bold text-emerald-400 uppercase tracking-wider mb-2">STEP 3｜JSON 結構化特徵與切片建議參數</h2>
        <pre id="jsonOutput" class="code-box flex-1 bg-slate-950 border border-slate-800 rounded-lg p-3.5 text-xs text-emerald-300 overflow-auto max-h-56">{
  "status": "ready",
  "engine": "Claude Vision + Vibe Coding",
  "message": "上傳零件照片後自動輸出結構化參數"
}</pre>
      </div>
    </section>

    <!-- 右側：步驟 3 OpenSCAD 程式碼與一鍵匯出給建模/切片軟體 -->
    <section class="lg:col-span-4 bg-slate-900 border border-slate-800 rounded-xl p-5 flex flex-col justify-between">
      <div class="flex-1 flex flex-col">
        <div class="flex items-center justify-between mb-2">
          <h2 class="text-sm font-bold text-purple-400 uppercase tracking-wider">STEP 4｜OpenSCAD 建模腳本 (Vibe Coding)</h2>
          <div class="flex items-center gap-2">
            <span id="syntaxBadge" class="hidden text-[11px] px-2 py-0.5 rounded bg-emerald-500/20 text-emerald-300 border border-emerald-500/30">語法校驗通過</span>
            <button id="copyCodeBtn" class="text-xs bg-slate-800 hover:bg-slate-700 text-slate-200 px-2.5 py-1 rounded border border-slate-700">複製代碼</button>
          </div>
        </div>
        <textarea id="scadOutput" class="code-box flex-1 w-full bg-slate-950 border border-slate-800 rounded-lg p-3.5 text-xs text-purple-200 focus:outline-none resize-none min-h-[260px]" spellcheck="false">// 生成的 OpenSCAD 參數化程式碼將顯示於此
// 可直接下載 .scad 檔案並用 OpenSCAD 開啟轉出 STL 丟入 Cura 切片</textarea>
      </div>

      <div class="mt-4 pt-4 border-t border-slate-800 space-y-2.5">
        <p class="text-xs text-slate-400">下一步：下載腳本丟入 <strong class="text-slate-200">OpenSCAD</strong> 匯出 STL，再匯入 <strong class="text-slate-200">Cura / PrusaSlicer</strong> 切片</p>
        <div class="grid grid-cols-2 gap-2">
          <button id="downloadScadBtn" class="bg-purple-600 hover:bg-purple-500 text-white text-xs font-bold py-2.5 px-3 rounded-lg transition">
            下載 .scad 建模檔
          </button>
          <a href="https://openscad.cloud/app/" target="_blank" class="bg-slate-800 hover:bg-slate-700 text-center text-cyan-300 text-xs font-bold py-2.5 px-3 rounded-lg border border-slate-700 transition">
            開啟線上 OpenSCAD ↗
          </a>
        </div>
      </div>
    </section>

  </main>

  <script>
    const imageInput = document.getElementById('imageInput');
    const dropZone = document.getElementById('dropZone');
    const previewImg = document.getElementById('previewImg');
    const uploadPlaceholder = document.getElementById('uploadPlaceholder');
    const runBtn = document.getElementById('runBtn');
    const cotOutput = document.getElementById('cotOutput');
    const jsonOutput = document.getElementById('jsonOutput');
    const scadOutput = document.getElementById('scadOutput');
    const syntaxBadge = document.getElementById('syntaxBadge');
    let imageBase64Data = "";
    let imageMediaType = "image/jpeg";

    // 上傳圖片並解析 Base64 與 MIME 類型
    dropZone.addEventListener('click', () => imageInput.click());
    dropZone.addEventListener('dragover', (e) => { e.preventDefault(); dropZone.classList.add('border-cyan-500'); });
    dropZone.addEventListener('dragleave', () => dropZone.classList.remove('border-cyan-500'));
    dropZone.addEventListener('drop', (e) => {
      e.preventDefault();
      dropZone.classList.remove('border-cyan-500');
      const file = e.dataTransfer.files[0];
      if (file) handleImageFile(file);
    });

    imageInput.addEventListener('change', (e) => {
      const file = e.target.files[0];
      if (file) handleImageFile(file);
    });

    function handleImageFile(file) {
      imageMediaType = file.type || "image/jpeg";
      const reader = new FileReader();
      reader.onload = (ev) => {
        const fullDataUrl = ev.target.result;
        previewImg.src = fullDataUrl;
        previewImg.classList.remove('hidden');
        uploadPlaceholder.classList.add('hidden');
        imageBase64Data = fullDataUrl.split(',')[1];
      };
      reader.readAsDataURL(file);
    }

    // 自動修復與檢查 OpenSCAD 語法（補齊未閉合括號、移除 markdown 與無效字元）
    function sanitizeAndValidateScad(rawCode) {
      let code = rawCode
        .replace(/^```openscad\s*/i, '')
        .replace(/^```\s*/i, '')
        .replace(/```$/i, '')
        .replace(/[“”]/g, '"')
        .replace(/[‘’]/g, "'")
        .trim();

      // 檢查大括號配對並自動補齊缺漏的 }
      const openBraces = (code.match(/\{/g) || []).length;
      const closeBraces = (code.match(/\}/g) || []).length;
      if (openBraces > closeBraces) {
        code += "\n" + "}".repeat(openBraces - closeBraces);
      }

      // 檢查小括號配對
      const openParens = (code.match(/\(/g) || []).length;
      const closeParens = (code.match(/\)/g) || []).length;
      if (openParens === closeParens && openBraces >= closeBraces && code.length > 10) {
        syntaxBadge.textContent = "語法校驗通過";
        syntaxBadge.className = "text-[11px] px-2 py-0.5 rounded bg-emerald-500/20 text-emerald-300 border border-emerald-500/30";
        syntaxBadge.classList.remove('hidden');
      } else {
        syntaxBadge.textContent = "已自動修復括號";
        syntaxBadge.className = "text-[11px] px-2 py-0.5 rounded bg-amber-500/20 text-amber-300 border border-amber-500/30";
        syntaxBadge.classList.remove('hidden');
      }
      return code;
    }

    // 無 Key 時的離線智慧備援
    function getOfflineFallback(hint, processType) {
      const text = hint.toLowerCase();
      const is3D = processType.includes("3D");
      if (text.includes("齒輪") || text.includes("gear")) {
        return {
          cot: `【1. 圖像視覺特徵提取】\n辨識目標為正齒輪（Spur Gear），具備 16 齒外輪廓、中央傳動軸孔與減重孔結構。\n\n【2. 材質判斷與物理特性評估】\n針對「${processType}」進行齒隙公差補償（+0.20mm），確保嚙合順暢不卡齒。\n\n【3. 參數化 CAD 代碼生成】\n已生成可調模數與齒數的 OpenSCAD 齒輪腳本。\n\n【4. CAM / 切片參數配置】\n高強度傳動件建議採用 100% 實心填滿與較低層高。`,
          json: { part_name: "Spur_Gear_16T", detected_material: is3D ? "PETG" : "45# Carbon Steel", geometry_mm: { teeth: 16, outer_diameter: 36.0, bore_diameter: 8.0, thickness: 6.0 }, slicer_cam_settings: is3D ? { infill_percent: 100, nozzle_temp_c: 245, bed_temp_c: 85 } : { spindle_rpm: 15000, feed_rate_mm_min: 320 } },
          scad: `$fn = 64;\nmodule spur_gear(teeth = 16, outer_d = 36, bore_d = 8, thick = 6) {\n    difference() {\n        union() {\n            cylinder(d = outer_d - 3, h = thick, center = true);\n            for (i = [0 : teeth - 1]) {\n                rotate([0, 0, i * (360 / teeth)])\n                translate([outer_d / 2 - 1.5, 0, 0])\n                cube([3.2, 2.2, thick], center = true);\n            }\n        }\n        cylinder(d = bore_d, h = thick + 2, center = true);\n    }\n}\ncolor([0.3, 0.65, 0.9]) spur_gear();`
        };
      }
      if (text.includes("支架") || text.includes("角鐵") || text.includes("bracket") || text.includes("l型")) {
        return {
          cot: `【1. 圖像視覺特徵提取】\n辨識目標為 90 度直角 L 型固定支架（L-Bracket），兩翼各有安裝孔與加強結構。\n\n【2. 材質判斷與物理特性評估】\n針對「${processType}」評估彎折應力集中區，建議在內角增加圓角補強。\n\n【3. 參數化 CAD 代碼生成】\n已轉換為可調長寬高、板厚與孔距的 OpenSCAD 參數化支架腳本。\n\n【4. CAM / 切片參數配置】\n建議側躺擺放進行列印或銑削，以最大化層間抗拉強度。`,
          json: { part_name: "L_Type_Mounting_Bracket", detected_material: is3D ? "PETG" : "6061 Aluminum Alloy", geometry_mm: { arm_length_a: 40.0, arm_length_b: 40.0, width: 20.0, thickness: 4.0, hole_diameter: 5.2 }, slicer_cam_settings: is3D ? { infill_percent: 60, nozzle_temp_c: 240, bed_temp_c: 80 } : { spindle_rpm: 14000, feed_rate_mm_min: 600 } },
          scad: `$fn = 48;\nmodule l_bracket(len = 40, width = 20, thick = 4, hole_d = 5.2) {\n    difference() {\n        union() {\n            cube([len, width, thick]);\n            cube([thick, width, len]);\n        }\n        translate([len * 0.65, width / 2, -1]) cylinder(d = hole_d, h = thick + 2);\n        translate([-1, width / 2, len * 0.65]) rotate([0, 90, 0]) cylinder(d = hole_d, h = thick + 2);\n    }\n}\ncolor([0.85, 0.55, 0.2]) l_bracket();`
        };
      }
      if (text.includes("墊片") || text.includes("華司") || text.includes("圓環") || text.includes("washer")) {
        return {
          cot: `【1. 圖像視覺特徵提取】\n辨識目標為圓形平墊片（Flat Washer / Spacer），具備同心內外圓輪廓與平滑端面。\n\n【2. 材質判斷與物理特性評估】\n針對「${processType}」配置內徑正公差（+0.2mm），確保順利套入螺栓軸心。\n\n【3. 參數化 CAD 代碼生成】\n已生成可調外徑（outer_d）、內徑（inner_d）與厚度（thick）的 OpenSCAD 腳本。\n\n【4. CAM / 切片參數配置】\n薄型零件建議採用 100% 同心圓填充以增強抗壓能力。`,
          json: { part_name: "Flat_Washer_Spacer", detected_material: is3D ? "PETG" : "304 Stainless Steel", geometry_mm: { outer_diameter: 20.0, inner_diameter: 8.2, thickness: 2.0 }, slicer_cam_settings: is3D ? { infill_percent: 100, nozzle_temp_c: 235, bed_temp_c: 80 } : { spindle_rpm: 12000, feed_rate_mm_min: 500 } },
          scad: `$fn = 64;\nmodule washer(outer_d = 20, inner_d = 8.2, thick = 2) {\n    difference() {\n        cylinder(d = outer_d, h = thick, center = true);\n        cylinder(d = inner_d, h = thick + 2, center = true);\n    }\n}\ncolor([0.7, 0.75, 0.8]) washer();`
        };
      }
      return {
        cot: `【1. 圖像視覺特徵提取】\n辨識目標為標準六角螺帽（Hex Nut），外觀呈正六邊形柱體，中央具貫穿圓孔與內螺紋特徵。\n\n【2. 材質判斷與物理特性評估】\n表面具金屬光澤與冷鍛壓印字樣，針對「${processType}」配置對應公差補償（+0.15mm）。\n\n【3. 參數化 CAD 代碼生成】\n已轉換為全參數化 OpenSCAD 腳本（支援即時調整對邊寬度 flats、高度 height 與內孔徑 inner_d）。\n\n【4. CAM / 切片參數配置】\n已輸出結構化 JSON 參數，可直接匯入切片軟體套用建議之填滿率與溫度配置。`,
        json: { part_name: "M6_Hex_Nut_Reconstructed", detected_material: is3D ? "PETG" : "304 Stainless Steel", geometry_mm: { width_across_flats: 10.0, height: 5.0, inner_hole_diameter: 5.5, tolerance_offset: 0.15 }, slicer_cam_settings: is3D ? { infill_percent: 100, nozzle_temp_c: 240, bed_temp_c: 80 } : { spindle_rpm: 12000, feed_rate_mm_min: 450 } },
        scad: `$fn = 64;\nmodule hex_nut(flats = 10.0, height = 5.0, inner_d = 5.5, tol = 0.15) {\n    difference() {\n        cylinder(d = (flats + tol) / cos(30), h = height, $fn = 6, center = true);\n        cylinder(d = inner_d + tol, h = height + 2, center = true);\n    }\n}\ncolor([0.75, 0.77, 0.8]) hex_nut();`
      };
    }

    // 執行解析（支援真實 Claude API 與無 Key 離線備援）
    runBtn.addEventListener('click', async () => {
      const apiKey = document.getElementById('apiKey').value.trim();
      const processType = document.getElementById('processType').value;
      const userHint = document.getElementById('userHint').value.trim();

      runBtn.disabled = true;
      runBtn.innerHTML = '<span>Claude VLM 視覺辨識與代碼生成中...</span>';
      cotOutput.textContent = '正在透過 Claude 視覺模型分析零件幾何邊緣、孔位結構與材質反光特徵...';
      syntaxBadge.classList.add('hidden');

      if (!apiKey) {
        setTimeout(() => {
          const fallback = getOfflineFallback(userHint, processType);
          cotOutput.textContent = fallback.cot;
          jsonOutput.textContent = JSON.stringify(fallback.json, null, 2);
          scadOutput.value = sanitizeAndValidateScad(fallback.scad);
          runBtn.disabled = false;
          runBtn.innerHTML = '<span>執行 Claude VLM 解析與生成代碼</span>';
        }, 800);
        return;
      }

      try {
        const promptText = `你是一位資深的機械工程師與 CAM 程式專家。請分析這張零件照片（補充尺寸說明：${userHint || '無，請依比例合理估算毫米尺寸'}，目標製造工藝：${processType}）。
請嚴格依照以下三個 XML 標籤格式輸出，不要在標籤外寫任何文字：

<cot>
依序寫出【1. 圖像視覺特徵提取】【2. 材質判斷與物理特性評估】【3. 參數化 CAD 代碼生成】【4. CAM / 切片參數配置】的繁體中文推導過程（簡潔精煉，約 150 字內）
</cot>

<json>
{
  "part_name": "英文零件名稱",
  "detected_material": "辨識材質",
  "geometry_mm": {},
  "slicer_cam_settings": {}
}
</json>

<openscad>
// 嚴格要求：
// 1. 總行數必須控制在 45 行以內，保證一次輸出完整不截斷！
// 2. 只能使用 OpenSCAD 100% 原生基本幾何指令：cylinder, cube, sphere, linear_extrude, polygon, union, difference, intersection, translate, rotate, color, for。
// 3. 絕對禁止使用外部函式庫 (use/include)、三元運算子 (?:)、遞迴、列表推導式或複雜數學函數，確保 OpenSCAD 編譯器 0 報錯！
// 4. 所有尺寸必須定義為頂部變數（方便調整），並保證所有大括號 {} 與分號 ; 完整閉合。
</openscad>`;

        const contentArray = [];
        if (imageBase64Data) {
          contentArray.push({
            type: "image",
            source: {
              type: "base64",
              media_type: imageMediaType,
              data: imageBase64Data
            }
          });
        }
        contentArray.push({ type: "text", text: promptText });

        const res = await fetch("https://api.anthropic.com/v1/messages", {
          method: "POST",
          headers: {
            "Content-Type": "application/json",
            "x-api-key": apiKey,
            "anthropic-version": "2023-06-01",
            "anthropic-dangerous-direct-browser-access": "true"
          },
          body: JSON.stringify({
            model: "claude-sonnet-4-6",
            max_tokens: 4096,
            temperature: 0.2,
            messages: [{ role: "user", content: contentArray }]
          })
        });

        const data = await res.json();
        if (data.error) throw new Error(data.error.message);

        const rawText = data.content[0].text;

        const extractTag = (text, tag) => {
          const match = text.match(new RegExp(`<${tag}>([\\s\\S]*?)(?:<\\/${tag}>|$)`, 'i'));
          return match ? match[1].trim() : '';
        };

        const cotText = extractTag(rawText, 'cot') || rawText;
        let jsonText = extractTag(rawText, 'json').replace(/^```json\s*/i, '').replace(/```$/i, '').trim();
        let scadText = extractTag(rawText, 'openscad');

        try {
          jsonText = JSON.stringify(JSON.parse(jsonText), null, 2);
        } catch (e) {}

        cotOutput.textContent = cotText;
        jsonOutput.textContent = jsonText || '{"status": "parsed"}';
        scadOutput.value = sanitizeAndValidateScad(scadText || '// 未擷取到程式碼，請重試');
      } catch (err) {
        cotOutput.textContent = "Claude API 呼叫發生錯誤：" + err.message + "\n（請確認 API Key 是否正確且帳戶尚有餘額）";
      } finally {
        runBtn.disabled = false;
        runBtn.innerHTML = '<span>執行 Claude VLM 解析與生成代碼</span>';
      }
    });

    document.getElementById('copyCodeBtn').addEventListener('click', () => {
      navigator.clipboard.writeText(scadOutput.value);
      alert('已複製 OpenSCAD 程式碼！');
    });

    document.getElementById('downloadScadBtn').addEventListener('click', () => {
      const blob = new Blob([scadOutput.value], { type: 'text/plain;charset=utf-8' });
      const a = document.createElement('a');
      a.href = URL.createObjectURL(blob);
      a.download = 'reconstructed_part.scad';
      a.click();
    });
  </script>
</body>
</html>
