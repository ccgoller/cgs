---
layout: default
title: Inventory Search
nav_order: 8
permalink: /inventory
---
# Inventory Search

Search the live inventory spreadsheet and filter items by any text value. Select any item name in the table to inspect all recorded fields, or select a column header to sort.

> Source sheet: [Inventory spreadsheet](https://docs.google.com/spreadsheets/d/18TwnlgLCAB2be3Lkxc88MYYK7kQ2talrEXlg7IwrvVI/edit?usp=drivesdk)

<div class="inv-top-actions">
  <a
    class="inventory-request-button"
    href="https://docs.google.com/spreadsheets/d/1ND5yHu2dxlJKNNGT6ja19kb7lLZpjMubFtNuRZ90mW4/edit?gid=85868532#gid=85868532"
    aria-label="Add Reagent Request (opens in a new tab)"
    target="_blank"
    rel="noopener"
  >+ Add Reagent Request</a>
  <button id="inventoryRefreshButton" class="inventory-button secondary" type="button">Refresh sheet</button>
  <button id="inventoryExportFilteredButton" class="inventory-button secondary" type="button" disabled>Export filtered CSV</button>
</div>

<section class="inv-panel" aria-label="Inventory search controls">
  <div class="inventory-controls" role="search" aria-label="Inventory search">
    <div class="inventory-control">
      <label class="inventory-label" for="inventorySearchInput">Search inventory (supports multiple keywords)</label>
      <input id="inventorySearchInput" class="inventory-input" type="search" placeholder="e.g., NaOH, Room 1515, Cabinet 1, SDS" autocomplete="off">
    </div>
    <div class="inventory-control">
      <label class="inventory-label" for="inventoryColumnSelect">Filter by column</label>
      <select id="inventoryColumnSelect" class="inventory-select">
        <option value="__all__">All columns</option>
      </select>
    </div>
    <button id="inventoryClearButton" class="inventory-button secondary" type="button">Clear</button>
  </div>
  <div id="inventoryLocationPills" class="inv-pills" role="group" aria-label="Quick filter by storage location"></div>
</section>

<div class="inv-stats">
  <div class="inv-stat"><div class="inv-stat-label">Matching Items</div><div id="statShown" class="inv-stat-val">—</div></div>
  <div class="inv-stat"><div class="inv-stat-label">Total Inventory</div><div id="statTotal" class="inv-stat-val">—</div></div>
  <div class="inv-stat"><div class="inv-stat-label">Storage Locations</div><div id="statLocations" class="inv-stat-val">—</div></div>
</div>

## Inventory Results

<section id="inventoryDetailPanel" class="inv-details-panel" hidden aria-labelledby="inventoryDetailTitle">
  <div class="inv-details-head">
    <h3 id="inventoryDetailTitle" tabindex="-1">Item details</h3>
    <button id="inventoryDetailClose" class="inventory-button secondary" type="button">Close</button>
  </div>
  <dl id="inventoryDetailGrid" class="inv-details-grid"></dl>
</section>

<div class="inv-toolbar">
  <p id="inventoryMeta" class="inventory-meta" role="status" aria-live="polite">Loading inventory…</p>
  <div class="inv-toolbar-btns">
    <button id="inventoryColumnsToggle" class="inventory-button secondary" type="button" aria-pressed="false" disabled>Show all populated columns</button>
  </div>
</div>

<div class="inventory-table-wrap" role="region" tabindex="0" aria-label="Scrollable inventory results table">
  <table id="inventoryTable" class="inventory-table" aria-label="Inventory results">
    <thead></thead>
    <tbody>
      <tr><td class="inventory-empty">Loading inventory…</td></tr>
    </tbody>
  </table>
</div>

<details class="inventory-chart-details">
  <summary>Inventory Totals Chart (select any bar to filter the table)</summary>
  <div class="inventory-controls inventory-chart-controls" role="group" aria-label="Inventory chart controls">
    <div class="inventory-control">
      <label class="inventory-label" for="inventoryChartGroupSelect">Group totals by</label>
      <select id="inventoryChartGroupSelect" class="inventory-select" disabled>
        <option value="">Loading columns…</option>
      </select>
    </div>
    <div class="inventory-control">
      <label class="inventory-label" for="inventoryChartValueSelect">Total using</label>
      <select id="inventoryChartValueSelect" class="inventory-select" disabled>
        <option value="__rows__">Row count</option>
      </select>
    </div>
  </div>
  <p id="inventoryChartSummary" class="inventory-chart-summary" role="status">Loading chart…</p>
  <div class="inventory-chart-export" role="group" aria-label="Inventory chart export options">
    <button id="inventoryChartExportImageButton" class="inventory-button secondary" type="button" disabled>Export chart PNG</button>
    <button id="inventoryChartExportCsvButton" class="inventory-button secondary" type="button" disabled>Export chart CSV</button>
  </div>
  <ul id="inventoryChartList" class="inventory-chart-list">
    <li class="inventory-empty">Loading chart…</li>
  </ul>
</details>

<script>
  (() => {
    const SHEET_ID = "18TwnlgLCAB2be3Lkxc88MYYK7kQ2talrEXlg7IwrvVI";
    const SHEET_GID = "0";
    const csvUrl = `https://docs.google.com/spreadsheets/d/${SHEET_ID}/gviz/tq?tqx=out:csv&gid=${SHEET_GID}`;

    const ESSENTIAL_PATTERNS = [
      /^chemical name$/i, /^item/i, /^reagent/i, /^name$/i,
      /^storage location$/i, /^sub-storage location$/i, /^storage requirements$/i,
      /^# of containers$/i, /^amount per container$/i, /^unit of measure$/i,
      /^concentration$/i, /^vendor$/i, /^catalog/i, /^cas/i,
      /^pi last name$/i, /^comments$/i, /^msds/i, /^expiration/i
    ];

    const $ = (id) => document.getElementById(id);
    const searchInput = $("inventorySearchInput");
    const columnSelect = $("inventoryColumnSelect");
    const clearButton = $("inventoryClearButton");
    const refreshButton = $("inventoryRefreshButton");
    const exportFilteredButton = $("inventoryExportFilteredButton");
    const columnsToggle = $("inventoryColumnsToggle");
    const locationPills = $("inventoryLocationPills");
    const statShown = $("statShown");
    const statTotal = $("statTotal");
    const statLocations = $("statLocations");
    const detailPanel = $("inventoryDetailPanel");
    const detailTitle = $("inventoryDetailTitle");
    const detailGrid = $("inventoryDetailGrid");
    const detailClose = $("inventoryDetailClose");
    const table = $("inventoryTable");
    const thead = table.querySelector("thead");
    const tbody = table.querySelector("tbody");
    const meta = $("inventoryMeta");
    const chartGroupSelect = $("inventoryChartGroupSelect");
    const chartValueSelect = $("inventoryChartValueSelect");
    const chartSummary = $("inventoryChartSummary");
    const chartList = $("inventoryChartList");
    const chartExportImageButton = $("inventoryChartExportImageButton");
    const chartExportCsvButton = $("inventoryChartExportCsvButton");

    let populatedHeaders = [];
    let essentialHeaders = [];
    let records = [];
    let filteredRecords = [];
    let currentChartSeries = [];
    let showAllColumns = false;
    let activeLocation = "__all__";
    let locationHeader = "";
    let sortState = { key: "", dir: "asc" };
    let lastDetailTrigger = null;

    const parseCsv = (text) => {
      const rows = [];
      let row = [], field = "", inQuotes = false;
      for (let i = 0; i < text.length; i++) {
        const c = text[i], n = text[i + 1];
        if (c === '"') {
          if (inQuotes && n === '"') { field += '"'; i++; }
          else inQuotes = !inQuotes;
        } else if (c === "," && !inQuotes) {
          row.push(field); field = "";
        } else if ((c === "\n" || c === "\r") && !inQuotes) {
          if (c === "\r" && n === "\n") i++;
          row.push(field);
          if (row.some((cell) => cell.trim() !== "")) rows.push(row);
          row = []; field = "";
        } else {
          field += c;
        }
      }
      row.push(field);
      if (row.some((cell) => cell.trim() !== "")) rows.push(row);
      return rows;
    };

    const visibleHeaders = () => (showAllColumns ? populatedHeaders : essentialHeaders);
    const parseCount = (val) => {
      const n = Number.parseFloat(String(val ?? "").replace(/[^0-9.-]/g, ""));
      return Number.isFinite(n) ? Math.max(0, n) : NaN;
    };
    const findHeader = (pattern, list = populatedHeaders) =>
      list.find((h) => pattern.test(h)) || "";

    const csvEscape = (v) => {
      const s = String(v ?? "");
      return /[",\r\n]/.test(s) ? `"${s.replace(/"/g, '""')}"` : s;
    };
    const downloadBlob = (blob, filename) => {
      const url = URL.createObjectURL(blob);
      const a = document.createElement("a");
      a.href = url; a.download = filename;
      document.body.appendChild(a); a.click(); a.remove();
      URL.revokeObjectURL(url);
    };

    const getRecordName = (record) => {
      const nameKey = findHeader(/^chemical name$/i) || findHeader(/item|reagent/i) || populatedHeaders[0];
      return (nameKey && record[nameKey]) ? record[nameKey] : "inventory item";
    };

    const appendHighlighted = (el, text, tokens, contextName, colName) => {
      const str = String(text ?? "");
      if (/^https?:\/\/\S+$/i.test(str.trim())) {
        const a = document.createElement("a");
        a.href = str.trim(); a.target = "_blank"; a.rel = "noopener";
        a.textContent = colName ? `Open ${colName}` : "Open link";
        const sr = document.createElement("span");
        sr.className = "sr-only";
        sr.textContent = ` for ${contextName || "item"} (opens in a new tab)`;
        a.appendChild(sr);
        a.addEventListener("click", (e) => e.stopPropagation());
        el.appendChild(a);
        return;
      }
      if (!tokens.length || !str) { el.textContent = str; return; }
      const escaped = tokens.map((t) => t.replace(/[.*+?^${}()|[\]\\]/g, "\\$&"));
      const re = new RegExp(`(${escaped.join("|")})`, "gi");
      const parts = str.split(re);
      parts.forEach((part, idx) => {
        if (idx % 2 === 1) {
          const m = document.createElement("mark");
          m.textContent = part;
          el.appendChild(m);
        } else if (part) {
          el.appendChild(document.createTextNode(part));
        }
      });
    };

    const getScrollBehavior = () => (window.matchMedia && window.matchMedia("(prefers-reduced-motion: reduce)").matches ? "auto" : "smooth");

    const showDetails = (record, triggerEl) => {
      lastDetailTrigger = triggerEl || document.activeElement;
      const itemName = getRecordName(record);
      detailTitle.textContent = itemName || "Inventory item details";
      detailGrid.replaceChildren();
      populatedHeaders.forEach((h) => {
        const v = record[h];
        if (!v) return;
        const dt = document.createElement("dt");
        dt.textContent = h;
        const dd = document.createElement("dd");
        appendHighlighted(dd, v, [], itemName, h);
        detailGrid.append(dt, dd);
      });
      detailPanel.hidden = false;
      detailPanel.scrollIntoView({ behavior: getScrollBehavior(), block: "nearest" });
      detailTitle.focus();
    };

    const closeDetails = (restoreFocus) => {
      detailPanel.hidden = true;
      if (restoreFocus && lastDetailTrigger && typeof lastDetailTrigger.focus === "function") {
        lastDetailTrigger.focus();
      }
    };

    const sortItems = (items) => {
      if (!sortState.key) return items;
      const { key, dir } = sortState;
      const mult = dir === "asc" ? 1 : -1;
      return [...items].sort((a, b) => {
        const av = String(a[key] ?? ""), bv = String(b[key] ?? "");
        const an = Number(av), bn = Number(bv);
        if (av !== "" && bv !== "" && Number.isFinite(an) && Number.isFinite(bn)) {
          return (an - bn) * mult;
        }
        return av.localeCompare(bv, undefined, { numeric: true, sensitivity: "base" }) * mult;
      });
    };

    const renderTable = (items, tokens) => {
      const cols = visibleHeaders();
      thead.replaceChildren();
      tbody.replaceChildren();

      if (!cols.length) {
        tbody.innerHTML = '<tr><td class="inventory-empty">No populated columns found in sheet.</td></tr>';
        return;
      }

      const trHead = document.createElement("tr");
      cols.forEach((col) => {
        const th = document.createElement("th");
        th.scope = "col";
        const isSorted = sortState.key === col;
        th.setAttribute("aria-sort", isSorted ? (sortState.dir === "asc" ? "ascending" : "descending") : "none");
        const btn = document.createElement("button");
        btn.type = "button";
        btn.className = "inv-sort-btn";
        const labelSpan = document.createElement("span");
        labelSpan.textContent = col;
        const arrowSpan = document.createElement("span");
        arrowSpan.setAttribute("aria-hidden", "true");
        arrowSpan.textContent = isSorted ? (sortState.dir === "asc" ? "▲" : "▼") : "↕";
        btn.append(labelSpan, arrowSpan);
        btn.addEventListener("click", () => {
          if (sortState.key === col) {
            sortState.dir = sortState.dir === "asc" ? "desc" : "asc";
          } else {
            sortState = { key: col, dir: "asc" };
          }
          applyFilter();
        });
        th.appendChild(btn);
        trHead.appendChild(th);
      });
      thead.appendChild(trHead);

      if (!items.length) {
        const tr = document.createElement("tr");
        const td = document.createElement("td");
        td.className = "inventory-empty";
        td.colSpan = cols.length;
        td.textContent = "No matching inventory items. Try fewer keywords or clear filters.";
        tr.appendChild(td);
        tbody.appendChild(tr);
      } else {
        const sorted = sortItems(items);
        const frag = document.createDocumentFragment();
        sorted.forEach((record) => {
          const itemName = getRecordName(record);
          const tr = document.createElement("tr");
          cols.forEach((col, colIdx) => {
            const td = document.createElement("td");
            if (colIdx === 0) {
              const trigger = document.createElement("button");
              trigger.type = "button";
              trigger.className = "inv-row-trigger";
              appendHighlighted(trigger, record[col] || "(Unnamed item)", tokens, itemName, col);
              const srHint = document.createElement("span");
              srHint.className = "sr-only";
              srHint.textContent = " — inspect all recorded fields";
              trigger.appendChild(srHint);
              trigger.addEventListener("click", () => showDetails(record, trigger));
              td.appendChild(trigger);
            } else {
              appendHighlighted(td, record[col] ?? "", tokens, itemName, col);
            }
            tr.appendChild(td);
          });
          frag.appendChild(tr);
        });
        tbody.appendChild(frag);
      }

      statShown.textContent = String(items.length);
      statTotal.textContent = String(records.length);
      exportFilteredButton.disabled = !items.length;
      const locNote = activeLocation === "__all__" ? "" : ` in ${activeLocation}`;
      meta.textContent = `Showing ${items.length} of ${records.length} items${locNote} (${cols.length} of ${populatedHeaders.length} populated columns visible).`;
    };

    const applyFilter = () => {
      const raw = searchInput.value.trim().toLowerCase();
      const tokens = raw ? raw.split(/\s+/).filter(Boolean) : [];
      const col = columnSelect.value;

      filteredRecords = records.filter((rec) => {
        if (activeLocation !== "__all__" && locationHeader) {
          const locVal = (rec[locationHeader] || "(Blank)").trim();
          if (locVal !== activeLocation) return false;
        }
        if (!tokens.length) return true;
        if (col !== "__all__") {
          const hay = String(rec[col] ?? "").toLowerCase();
          return tokens.every((t) => hay.includes(t));
        }
        const rowHay = populatedHeaders.map((h) => String(rec[h] ?? "")).join(" ").toLowerCase();
        return tokens.every((t) => rowHay.includes(t));
      });

      renderTable(filteredRecords, tokens);
      renderInventoryChart();
    };

    const buildLocationPills = () => {
      locationPills.replaceChildren();
      const primaryLoc = findHeader(/^storage location$/i) || findHeader(/location|room|lab/i);
      const subLoc = findHeader(/^sub-storage location$/i);
      const countValues = (hdr) => {
        const m = new Map();
        if (!hdr) return m;
        records.forEach((r) => {
          const v = (r[hdr] || "").trim() || "(Blank)";
          m.set(v, (m.get(v) || 0) + 1);
        });
        return m;
      };
      let counts = countValues(primaryLoc);
      locationHeader = primaryLoc;
      if (subLoc && counts.size <= 2) {
        const subCounts = countValues(subLoc);
        if (subCounts.size > 2) {
          counts = subCounts;
          locationHeader = subLoc;
        }
      }
      if (!locationHeader) { statLocations.textContent = "—"; return; }

      const locs = Array.from(counts.entries()).sort((a, b) => b[1] - a[1]);
      statLocations.textContent = String(locs.length);

      const makePill = (label, value, count) => {
        const b = document.createElement("button");
        b.type = "button";
        b.className = "inv-pill";
        b.textContent = count != null ? `${label} (${count})` : label;
        b.setAttribute("aria-pressed", String(activeLocation === value));
        b.addEventListener("click", () => {
          activeLocation = value;
          locationPills.querySelectorAll(".inv-pill").forEach((el) => el.setAttribute("aria-pressed", "false"));
          b.setAttribute("aria-pressed", "true");
          applyFilter();
        });
        locationPills.appendChild(b);
      };

      makePill("All locations", "__all__", records.length);
      locs.slice(0, 12).forEach(([loc, cnt]) => makePill(loc, loc, cnt));
    };

    const getNumericHeaders = () =>
      populatedHeaders.filter((h) => records.some((r) => Number.isFinite(parseCount(r[h]))));

    const populateControls = () => {
      columnSelect.innerHTML = '<option value="__all__">All columns</option>';
      populatedHeaders.forEach((h) => {
        const opt = document.createElement("option");
        opt.value = h; opt.textContent = h;
        columnSelect.appendChild(opt);
      });

      const numericHeaders = getNumericHeaders();
      const prefGroup = findHeader(/^storage location$/i) || findHeader(/sub-storage|location|category|vendor|pi last name/i) || populatedHeaders[0] || "";
      const prefVal = findHeader(/^# of containers$|count|qty|quantity/i, numericHeaders) || "__rows__";

      chartGroupSelect.innerHTML = "";
      populatedHeaders.forEach((h) => {
        const opt = document.createElement("option");
        opt.value = h; opt.textContent = h;
        chartGroupSelect.appendChild(opt);
      });
      chartValueSelect.innerHTML = '<option value="__rows__">Row count</option>';
      numericHeaders.forEach((h) => {
        const opt = document.createElement("option");
        opt.value = h; opt.textContent = h;
        chartValueSelect.appendChild(opt);
      });
      chartGroupSelect.disabled = !populatedHeaders.length;
      chartValueSelect.disabled = !populatedHeaders.length;
      if (prefGroup) chartGroupSelect.value = prefGroup;
      chartValueSelect.value = prefVal;

      const hasExtra = populatedHeaders.length > essentialHeaders.length;
      columnsToggle.disabled = !hasExtra;
      columnsToggle.hidden = !hasExtra;
      columnsToggle.textContent = showAllColumns
        ? `Show essential columns (${essentialHeaders.length})`
        : `Show all populated columns (${populatedHeaders.length})`;
    };

    const formatTotal = (v) => Number.isInteger(v) ? String(v) : v.toLocaleString(undefined, { maximumFractionDigits: 2 });

    const renderInventoryChart = () => {
      const gKey = chartGroupSelect.value;
      const vKey = chartValueSelect.value;
      const source = filteredRecords.length ? filteredRecords : records;
      const map = new Map();
      source.forEach((r) => {
        const name = (r[gKey] || "").trim() || "(Blank)";
        const inc = vKey === "__rows__" ? 1 : parseCount(r[vKey]);
        if (!Number.isFinite(inc) || inc <= 0) return;
        map.set(name, (map.get(name) || 0) + inc);
      });
      currentChartSeries = Array.from(map.entries())
        .map(([name, total]) => ({ name, total }))
        .sort((a, b) => b.total - a.total || a.name.localeCompare(b.name));

      chartList.replaceChildren();
      const has = currentChartSeries.length > 0;
      chartExportImageButton.disabled = !has;
      chartExportCsvButton.disabled = !has;
      if (!gKey || !has) {
        chartSummary.textContent = "No grouped totals available for the current view.";
        chartList.innerHTML = '<li class="inventory-empty">No grouped totals available.</li>';
        return;
      }

      const maxVal = Math.max(...currentChartSeries.map((x) => x.total), 1);
      const valLabel = vKey === "__rows__" ? "row count" : vKey;
      chartSummary.textContent = `${currentChartSeries.length} groups by ${gKey} using ${valLabel} (select any bar to filter).`;

      const frag = document.createDocumentFragment();
      currentChartSeries.slice(0, 25).forEach((item) => {
        const li = document.createElement("li");
        const btn = document.createElement("button");
        btn.type = "button";
        btn.className = "inventory-chart-row";
        btn.setAttribute("aria-label", `${item.name}: ${formatTotal(item.total)} (${valLabel}). Filter inventory by ${gKey}`);
        btn.title = `Filter inventory by ${gKey}: ${item.name}`;
        btn.innerHTML = `<span class="inventory-chart-name"></span><span class="inventory-chart-track" aria-hidden="true"><span class="inventory-chart-fill" style="width:${(item.total / maxVal) * 100}%"></span></span><span class="inventory-chart-total">${formatTotal(item.total)}</span>`;
        btn.querySelector(".inventory-chart-name").textContent = item.name;
        btn.addEventListener("click", () => {
          columnSelect.value = gKey;
          searchInput.value = item.name === "(Blank)" ? "" : item.name;
          applyFilter();
          searchInput.scrollIntoView({ behavior: getScrollBehavior(), block: "center" });
          searchInput.focus();
        });
        li.appendChild(btn);
        frag.appendChild(li);
      });
      chartList.appendChild(frag);
    };

    const exportFilteredCsv = () => {
      if (!filteredRecords.length) return;
      const cols = visibleHeaders();
      const lines = [
        cols.map(csvEscape).join(","),
        ...sortItems(filteredRecords).map((r) => cols.map((c) => csvEscape(r[c] ?? "")).join(","))
      ];
      downloadBlob(new Blob([lines.join("\r\n") + "\r\n"], { type: "text/csv;charset=utf-8;" }), "inventory-filtered.csv");
    };

    const exportChartCsv = () => {
      if (!currentChartSeries.length) return;
      const g = chartGroupSelect.value || "Group";
      const v = chartValueSelect.value === "__rows__" ? "Row count" : chartValueSelect.value;
      const lines = [[g, v].map(csvEscape).join(","), ...currentChartSeries.map((i) => [i.name, i.total].map(csvEscape).join(","))];
      downloadBlob(new Blob([lines.join("\r\n") + "\r\n"], { type: "text/csv;charset=utf-8;" }), "inventory-chart.csv");
    };

    const exportChartPng = () => {
      if (!currentChartSeries.length) return;
      const pad = 28, rowH = 32, lw = 260, bw = 420, tw = 90;
      const rows = currentChartSeries.slice(0, 30);
      const w = pad * 2 + lw + bw + tw + 30, h = pad * 2 + 64 + rows.length * rowH;
      const canvas = document.createElement("canvas");
      canvas.width = w * 2; canvas.height = h * 2;
      const ctx = canvas.getContext("2d");
      ctx.scale(2, 2);
      ctx.fillStyle = "#ffffff"; ctx.fillRect(0, 0, w, h);
      ctx.fillStyle = "#1b1b1b"; ctx.font = "700 20px Roboto, sans-serif";
      ctx.fillText("Inventory Totals Chart", pad, pad + 18);
      ctx.fillStyle = "#525252"; ctx.font = "400 13px Roboto, sans-serif";
      ctx.fillText(chartSummary.textContent.slice(0, 110), pad, pad + 40);
      const max = Math.max(...rows.map((r) => r.total), 1);
      rows.forEach((item, i) => {
        const y = pad + 62 + i * rowH;
        ctx.fillStyle = "#1b1b1b"; ctx.font = "600 13px Roboto, sans-serif"; ctx.textBaseline = "middle";
        ctx.fillText(item.name.slice(0, 34), pad, y + 8);
        ctx.fillStyle = "#e3dfda"; ctx.fillRect(pad + lw + 10, y + 1, bw, 14);
        ctx.fillStyle = "#cc0000"; ctx.fillRect(pad + lw + 10, y + 1, (item.total / max) * bw, 14);
        ctx.fillStyle = "#1b1b1b"; ctx.textAlign = "right";
        ctx.fillText(formatTotal(item.total), w - pad, y + 8);
        ctx.textAlign = "left";
      });
      canvas.toBlob((b) => b && downloadBlob(b, "inventory-totals-chart.png"), "image/png");
    };

    const loadSheet = async () => {
      meta.textContent = "Loading live inventory…";
      refreshButton.disabled = true;
      try {
        const res = await fetch(csvUrl, { cache: "no-store" });
        if (!res.ok) throw new Error(`HTTP ${res.status}`);
        const rows = parseCsv(await res.text());
        if (!rows.length) throw new Error("Empty sheet");

        const rawHeaders = rows[0].map((h) => (h || "").trim());
        const rawRecords = rows.slice(1).map((cells) => {
          const obj = {};
          rawHeaders.forEach((h, i) => { if (h) obj[h] = (cells[i] || "").trim(); });
          return obj;
        }).filter((r) => Object.values(r).some((v) => v !== ""));

        populatedHeaders = rawHeaders.filter((h, idx) =>
          h && rawHeaders.indexOf(h) === idx && rawRecords.some((r) => r[h])
        );
        const matchedEssential = [];
        ESSENTIAL_PATTERNS.forEach((re) => {
          populatedHeaders.forEach((h) => {
            if (re.test(h) && !matchedEssential.includes(h)) matchedEssential.push(h);
          });
        });
        essentialHeaders = matchedEssential.length >= 3 ? matchedEssential : populatedHeaders.slice(0, 8);
        records = rawRecords;

        populateControls();
        buildLocationPills();
        applyFilter();
      } catch (err) {
        thead.replaceChildren();
        tbody.innerHTML = '<tr><td class="inventory-empty">Could not load sheet data. Ensure the sheet is shared for public viewing.</td></tr>';
        meta.textContent = "Inventory load failed.";
        chartSummary.textContent = "Chart unavailable because inventory data could not be loaded.";
        chartList.innerHTML = '<li class="inventory-empty">Chart unavailable.</li>';
        console.error(err);
      } finally {
        refreshButton.disabled = false;
      }
    };

    searchInput.addEventListener("input", applyFilter);
    columnSelect.addEventListener("change", applyFilter);
    chartGroupSelect.addEventListener("change", renderInventoryChart);
    chartValueSelect.addEventListener("change", renderInventoryChart);
    exportFilteredButton.addEventListener("click", exportFilteredCsv);
    chartExportCsvButton.addEventListener("click", exportChartCsv);
    chartExportImageButton.addEventListener("click", exportChartPng);
    refreshButton.addEventListener("click", loadSheet);
    detailClose.addEventListener("click", () => closeDetails(true));
    detailPanel.addEventListener("keydown", (e) => {
      if (e.key === "Escape") closeDetails(true);
    });
    columnsToggle.addEventListener("click", () => {
      showAllColumns = !showAllColumns;
      columnsToggle.setAttribute("aria-pressed", String(showAllColumns));
      columnsToggle.textContent = showAllColumns
        ? `Show essential columns (${essentialHeaders.length})`
        : `Show all populated columns (${populatedHeaders.length})`;
      applyFilter();
    });
    clearButton.addEventListener("click", () => {
      searchInput.value = "";
      columnSelect.value = "__all__";
      activeLocation = "__all__";
      sortState = { key: "", dir: "asc" };
      closeDetails(false);
      locationPills.querySelectorAll(".inv-pill").forEach((b, i) => b.setAttribute("aria-pressed", String(i === 0)));
      applyFilter();
      searchInput.focus();
    });

    loadSheet();
  })();
</script>
