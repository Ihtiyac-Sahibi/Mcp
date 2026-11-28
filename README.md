# İhtiyaç Sahibi — Remote MCP Server

[![Endpoint](https://img.shields.io/badge/MCP-Streamable%20HTTP-15803d)](https://mcp.ihtiyacsahibi.com/mcp)
[![KVKK](https://img.shields.io/badge/KVKK%20Madde%209-Zero--PII-0284c7)](https://ihtiyacsahibi.com/kvkk)
[![Auth](https://img.shields.io/badge/Auth-None%20(Read--Only)-64748b)](https://ihtiyacsahibi.com)

Official **Remote Model Context Protocol (MCP)** server for **[ihtiyacsahibi.com](https://ihtiyacsahibi.com)** — Turkey's non-profit, 100% free community item-sharing and solidarity platform.

> **Note:** This public repository contains documentation and the official MCP Registry manifest (`server.json`) only. No backend source code is hosted here.

---

## Live Endpoint

```text
https://mcp.ihtiyacsahibi.com/mcp
```

- **Transport:** Stateless Streamable HTTP (JSON-RPC 2.0 over HTTPS)
- **Authentication:** None required (public read-only anonymous catalog)
- **Privacy (KVKK Article 9 / Zero-PII):** Returns strictly structured, anonymous catalog metadata only. Free-text descriptions, user identities, phone numbers, emails, neighborhoods, coordinates, and listing photos are **never** exposed over MCP. Titles pass through a server-side PII sanitizer. Users follow canonical `https://ihtiyacsahibi.com/ilan/...` links to view full details or request an item directly on our servers in Turkey.

---

## Available Tools (Read-Only)

All tools declare `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`, and `openWorldHint: false`.

| Tool | Title | Description |
| :--- | :--- | :--- |
| `search_free_items` | Ücretsiz Eşya İlanı Ara | Search active, approved free item listings by keyword, city (`city`), district (`district`), or category (`category`). Returns up to 10 anonymous items with canonical links. |
| `get_item_details` | İlan Özeti ve Başvuru Bağlantısı | Fetch the structured, anonymous summary (title, category, condition, city, district, delivery type, active status, canonical URL) for a specific listing ID, serial number, or slug. |
| `get_platform_stats` | Platform İstatistikleri | Retrieve live counts of active free listings, listings added in the last 24 hours, and top categories (nationwide or filtered by `city`) with canonical category links. |

### Example Prompts
- *"İstanbul Kadıköy'de ücretsiz bebek arabası veya çalışma masası var mı?"*
- *"Ankara'da şu an hangi kategorilerde ücretsiz eşya ilanları var?"*
- *"ihtiyacsahibi.com'daki güncel ücretsiz eşya istatistiklerini göster."*

---

## Connect Your AI Client

### Claude (Web & Desktop)
1. Open **Settings → Connectors → Add custom connector**.
2. Enter URL: `https://mcp.ihtiyacsahibi.com/mcp`
3. Authentication: **None**.

### ChatGPT (Custom MCP Connector)
1. Enable Developer Mode / Connectors in ChatGPT settings.
2. Add a custom MCP server with URL `https://mcp.ihtiyacsahibi.com/mcp` (No Authentication).

### Gemini CLI
Install directly as a Gemini CLI extension:

```sh
gemini extensions install https://github.com/Ihtiyac-Sahibi/Mcp
```

### Cursor / Windsurf / VS Code / Antigravity
Add the following entry to your `mcpServers` configuration:

```json
{
  "mcpServers": {
    "ihtiyacsahibi": {
      "url": "https://mcp.ihtiyacsahibi.com/mcp"
    }
  }
}
```

---

## Türkçe Özet

**[ihtiyacsahibi.com](https://ihtiyacsahibi.com)**, Türkiye genelinde ihtiyaç fazlası kullanılabilir eşyaların tamamen **ücretsiz** olarak ihtiyaç sahiplerine ulaştırıldığı, kâr amacı gütmeyen bir sosyal dayanışma platformudur.

- **Canlı Uç Nokta:** `https://mcp.ihtiyacsahibi.com/mcp` (Streamable HTTP, salt-okunur, kimlik doğrulamasız)
- **%100 KVKK Madde 9 Uyumu (Sıfır Kişisel Veri):** MCP yanıtlarında hiçbir kişisel veri (`userId`, ad-soyad, telefon, e-posta, mahalle/açık adres, ham ilan açıklaması veya fotoğraf URL'si) yer almaz; veritabanında sütun bazlı salt-okunur `mcp_readonly` rolü ve başlık PII temizleyicisi kullanılır.
- **Kanonik Yönlendirme:** İlanın tam detayları ve ücretsiz talep başvurusu için kullanıcılar doğrudan Türkiye'deki `https://ihtiyacsahibi.com/ilan/...` sayfasına yönlendirilir.

---

## Legal & Support
- **Website:** https://ihtiyacsahibi.com
- **Privacy Policy (Gizlilik Politikası):** https://ihtiyacsahibi.com/gizlilik-politikasi
- **KVKK Aydınlatma Metni:** https://ihtiyacsahibi.com/kvkk
- **Contact (İletişim):** https://ihtiyacsahibi.com/iletisim
