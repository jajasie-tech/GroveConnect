(function () {
  'use strict';

  const node = document.getElementById('dashboard-data');
  if (!node) return;

  let data;
  try {
    data = JSON.parse(node.textContent || '{}');
  } catch (error) {
    console.error('Dashboard data could not be read.', error);
    return;
  }

  const palette = [
    '#b9ee8e',
    '#8ee3a9',
    '#51cdb5',
    '#28a8b1',
    '#126d88',
    '#073f67',
    '#e8c85d',
    '#e99d64',
  ];

  const escapeHTML = (value) =>
    String(value ?? '').replace(/[&<>"']/g, (char) => ({
      '&': '&amp;',
      '<': '&lt;',
      '>': '&gt;',
      '"': '&quot;',
      "'": '&#039;',
    }[char]));

  const empty = '<div class="chart-empty">No records yet. Information will appear here as the system is used.</div>';
  const format = (value) => new Intl.NumberFormat().format(Number(value || 0));

  function renderDonut(target, statuses) {
    const entries = Object.entries(statuses || {}).filter(([, value]) => Number(value) > 0);
    const total = entries.reduce((sum, [, value]) => sum + Number(value), 0);

    if (!total) {
      target.innerHTML = empty;
      return;
    }

    let cursor = 0;
    const segments = entries.map(([label, value], index) => {
      const start = cursor;
      cursor += (Number(value) / total) * 100;
      return `${palette[index % palette.length]} ${start}% ${cursor}%`;
    });

    const legendItems = entries
      .map(([label, value], i) => {
        const color = palette[i % palette.length];
        return `
          <div class="legend-item">
            <span class="legend-dot" style="background:${color}"></span>
            <span>${escapeHTML(label)}: <strong>${format(value)}</strong></span>
          </div>
        `;
      })
      .join('');

    target.innerHTML = `
      <div class="chart-donut-wrap">
        <div class="donut" role="img" aria-label="Complaint status distribution" style="background:conic-gradient(${segments.join(',')})">
          <div class="donut-center">${format(total)}<small>Total</small></div>
        </div>
        <div class="legend">${legendItems}</div>
      </div>
    `;
  }

  function renderBars(target, rows, options) {
    if (!rows || !rows.length) {
      target.innerHTML = empty;
      return;
    }

    const max = Math.max(1, ...rows.map((row) => Number(row.value || 0)));
    const labelWidth = options && options.wideLabels ? 'minmax(125px,1.2fr)' : 'minmax(80px,1.1fr)';

    const items = rows
      .map((row, index) => {
        const pct = Math.max(2, (Number(row.value || 0) / max) * 100);
        const color = palette[index % palette.length];
        return `
          <div class="bar-row" style="grid-template-columns:${labelWidth} 2fr 28px">
            <span class="bar-label" title="${escapeHTML(row.label)}">${escapeHTML(row.label)}</span>
            <span class="bar-track">
              <span class="bar-fill" style="display:block;width:${pct}%;background:${color}"></span>
            </span>
            <span class="bar-value">${format(row.value)}</span>
          </div>
        `;
      })
      .join('');

    target.innerHTML = `<div class="bar-list">${items}</div>`;
  }

  function renderBubbles(target, rows) {
    if (!rows || !rows.length || rows.every((row) => Number(row.value || 0) === 0)) {
      target.innerHTML = empty;
      return;
    }

    const max = Math.max(1, ...rows.map((row) => Number(row.value || 0)));

    const items = rows
      .map((row, index) => {
        const value = Number(row.value || 0);
        const size = Math.round(48 + Math.sqrt(value / max) * 62);
        const color = palette[index % palette.length];
        return `
          <div class="bubble" title="${escapeHTML(row.label)}: ${format(value)} comments" style="--size:${size}px;--bubble:${color}">
            <span>${escapeHTML(row.label)}<br>${format(value)}</span>
          </div>
        `;
      })
      .join('');

    target.innerHTML = `<div class="bubble-cloud">${items}</div>`;
  }

  function renderTreemap(target, rows) {
    if (!rows || !rows.length) {
      target.innerHTML = empty;
      return;
    }

    const items = rows
      .map((row, index) => {
        const bgColor = palette[index % palette.length];
        const textColor = index % palette.length < 4 ? '#063e63' : '#fff';
        return `
          <div class="tree-cell" style="--tree:${bgColor};color:${textColor}">
            <span>${escapeHTML(row.label)}</span>
            <strong>${format(row.value)}</strong>
          </div>
        `;
      })
      .join('');

    target.innerHTML = `<div class="treemap">${items}</div>`;
  }

  function renderLine(target, series, label) {
    const labels = series && series.labels ? series.labels : [];
    const values = series && series.values ? series.values.map(Number) : [];

    if (!values.length || values.every((value) => value === 0)) {
      target.innerHTML = empty;
      return;
    }

    const width = 620;
    const height = 205;
    const padX = 26;
    const padY = 24;
    const max = Math.max(1, ...values);
    const min = Math.min(0, ...values);
    const plotH = height - padY * 2;
    const plotW = width - padX * 2;

    const points = values.map((value, index) => {
      const x = padX + (values.length === 1 ? plotW / 2 : (index * plotW) / (values.length - 1));
      const y = height - padY - ((value - min) / (max - min || 1)) * plotH;
      return { x, y, value, index };
    });

    const path = points
      .map((point, index) => (index ? 'L' : 'M') + point.x.toFixed(1) + ' ' + point.y.toFixed(1))
      .join(' ');

    const guide = [0, 1, 2]
      .map((i) => {
        const y = padY + (i * plotH) / 2;
        return `<line x1="${padX}" y1="${y}" x2="${width - padX}" y2="${y}" stroke="#e7efed" stroke-width="1"/>`;
      })
      .join('');

    const labelsMarkup = points
      .map((point) => {
        const title = `${escapeHTML(labels[point.index] || '')} — ${format(point.value)}`;
        return `<circle cx="${point.x}" cy="${point.y}" r="3.5" fill="#087f98"><title>${title}</title></circle>`;
      })
      .join('');

    const valueLabels = points
      .map((point) => {
        const yPos = Math.max(13, point.y - 9);
        return `<text x="${point.x}" y="${yPos}" text-anchor="middle" font-size="10" fill="#35545f">${format(point.value)}</text>`;
      })
      .join('');

    const ticks = points
      .map((point, index) => {
        if (index % 2 === 0 || index === points.length - 1) {
          return `<text x="${point.x}" y="${height - 3}" text-anchor="middle" font-size="9" fill="#72858b">${escapeHTML(labels[index] || '')}</text>`;
        }
        return '';
      })
      .join('');

    target.innerHTML = `
      <svg class="line-chart" viewBox="0 0 ${width} ${height}" role="img" aria-label="${escapeHTML(label)}">
        ${guide}
        <path d="${path}" fill="none" stroke="#078ba5" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"/>
        ${labelsMarkup}
        ${valueLabels}
        ${ticks}
      </svg>
    `;
  }

  document.querySelectorAll('[data-chart]').forEach(function (target) {
    switch (target.getAttribute('data-chart')) {
      case 'status':
        renderDonut(target, data.status);
        break;
      case 'category':
        renderBars(target, data.categories, { wideLabels: true });
        break;
      case 'comments':
        renderBubbles(target, data.comments);
        break;
      case 'engagement':
        renderBars(target, data.engagement, { wideLabels: true });
        break;
      case 'activities':
        renderTreemap(target, data.activities);
        break;
      case 'complaint-months':
        renderLine(target, data.complaint_months, 'Monthly complaint submissions');
        break;
      case 'activity-months':
        renderLine(target, data.activity_months, 'Monthly system activity');
        break;
      default:
        target.innerHTML = empty;
    }
  });
})();
