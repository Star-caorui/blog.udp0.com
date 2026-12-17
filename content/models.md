+++
title = "近期好用的大模型"
description = "近期值得关注的 AI 模型列表，点开可在 models.dev 查看规格、价格与提供方。"
date = 2026-12-17T00:00:00+08:00
slug = "models"
+++

<div id="content"></div>

<script>
(() => {
"use strict";

// Homepage rules

const HOMEPAGE_UPDATED_AFTER = "2026-11-14";
const HISTORICAL_MODEL_ALLOWLIST = new Set([
  "openai/gpt-6-astra",
  "openai/gpt-6.1-sol",
  "openai/gpt-5.6-sol",
  "openai/gpt-6.1-terra",
  "openai/gpt-5.6-terra",
  "anthropic/claude-fable-5-2",
  "anthropic/claude-fable-5-1",
  "anthropic/claude-fable-5",
  "anthropic/claude-opus-5-5",
  "anthropic/claude-opus-5",
  "anthropic/claude-opus-4-8",
  "anthropic/claude-sonnet-5-5",
  "google/gemini-4-carbon",
  "google/gemini-4-hydrogen",
  "meta/muse-ember-1.0",
  "xai/grok-4.7"
]);
// Never shown on the homepage, even if recently updated or allowlisted.
const HOMEPAGE_MODEL_BLOCKLIST = new Set([
  "google/gemini-4-argon",
  "google/gemini-4-neon",
  "tencent/hy-mt3-1.8b",
  "tencent/hy-mt3-7b",
  "tencent/hy-mt3-30b-a3b"
]);
function isHomepageModel(model) {
  if (HOMEPAGE_MODEL_BLOCKLIST.has(model.id))
    return false;
  // Healthcare variants are a base model plus a clinical harness; hide them all.
  if (model.id.endsWith("-healthcare"))
    return false;
  if (HISTORICAL_MODEL_ALLOWLIST.has(model.id))
    return true;
  const updated = model.last_updated;
  return Boolean(updated && /^\d{4}-\d{2}(?:-\d{2})?$/.test(updated) && updated > HOMEPAGE_UPDATED_AFTER);
}

const HTML_ESCAPES = { "&": "&amp;", "<": "&lt;", ">": "&gt;", "'": "&#39;", '"': "&quot;" };
const escapeHtml = (value) => String(value).replace(/[&<>'"]/g, (char) => HTML_ESCAPES[char]);

async function load() {
  const response = await fetch("https://models.dev/models.json?type=chat");
  if (!response.ok) throw new Error(`HTTP ${response.status}`);
  const models = Object.entries(await response.json())
    .filter(([id, model]) => typeof model?.name === "string" && isHomepageModel({ ...model, id }))
    .map(([id, model]) => ({
      id,
      name: model.name,
      updated: String(model.last_updated ?? ""),
      released: String(model.release_date ?? ""),
    }))
    // Newest first.
    .sort((a, b) => b.updated.localeCompare(a.updated) || b.released.localeCompare(a.released) ||
      a.name.localeCompare(b.name));
  document.querySelector("#content").innerHTML = `<table aria-label="Models">
    <thead><tr><th scope="col">Model</th><th scope="col">Updated</th></tr></thead>
    <tbody>${models.map((model) => `<tr>
      <td><a href="https://models.dev/models/${model.id.split("/").map(encodeURIComponent).join("/")}/">${escapeHtml(model.name)}</a></td>
      <td><time>${escapeHtml(model.updated || "-")}</time></td></tr>`).join("")}</tbody></table>
    ${models.length ? "" : "<p>No data available.</p>"}`;
}

load().catch((error) => console.error("Unable to load the models", error));
})();
</script>
