<p align="center"><a href="../../README.md">English</a> · <strong>ไทย</strong> · <a href="README_zh.md">简体中文</a></p>

# rea-captcha

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-masakaai-rea-captcha-70fd2d7e/badge.svg)](https://www.tensorblock.co/mcp/servers/github-masakaai-rea-captcha-70fd2d7e)

**ตรวจจับด่านยืนยันแบบ local-first และส่งต่อให้มนุษย์อย่างปลอดภัยสำหรับ browser agent**

[![npm](https://img.shields.io/npm/v/rea-captcha.svg)](https://www.npmjs.com/package/rea-captcha) [![MCP Registry](https://img.shields.io/badge/MCP_Registry-rea--captcha-5c6ac4.svg)](https://registry.modelcontextprotocol.io/v0.1/servers?search=io.github.masakaai%2Frea-captcha) [![skills.sh](https://skills.sh/b/masakaai/rea-captcha)](https://skills.sh/masakaai/rea-captcha/rea-captcha) [![Discord](https://img.shields.io/discord/1555850967147356162?label=Discord&logo=discord&color=5865F2)](https://discord.gg/8Ybc32NcMt)

rea-captcha ช่วยไม่ให้ browser agent อย่าง browser-use ติดค้างกลางงานเพราะ CAPTCHA โดยใช้ Playwright/CDP session ที่ agent มีอยู่แล้ว ในการทดสอบที่ได้รับอนุญาตหรือหน้าที่เป็นเจ้าของ agent จะทำ interaction เองและทำงานต่อเมื่อมีหลักฐานผ่านใหม่จากเซิร์ฟเวอร์เท่านั้น

Jet Browser เป็น adapter เสริม ไม่ใช่ dependency หรือ runtime เริ่มต้น ไม่มี hosted solver, telemetry หรือคำกล่าวอ้างเรื่องการหลบเลี่ยงแบบ stealth

## เมทริกซ์การยืนยันแบบ Agentic

<table align="center">
  <tr>
    <td align="center" width="50%">
      <strong>Google reCAPTCHA v2</strong><br>
      <img src="../assets/demos/recaptcha.gif" alt="ขั้นตอน reCAPTCHA" width="100%">
    </td>
    <td align="center" width="50%">
      <strong>Cloudflare Turnstile</strong><br>
      <img src="../assets/demos/turnstile.gif" alt="ขั้นตอน Turnstile" width="100%">
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <strong>hCaptcha</strong><br>
      <img src="../assets/demos/hcaptcha.gif" alt="ขั้นตอน hCaptcha" width="100%">
    </td>
    <td align="center" width="50%">
      <strong>รูปภาพ/ข้อความที่เป็นเจ้าของ</strong><br>
      <img src="../assets/demos/image-text.gif" alt="ขั้นตอนรูปภาพและข้อความ" width="100%">
    </td>
  </tr>
</table>

ทั้งสี่กรณีตรวจสอบเส้นทางที่ได้รับการป้องกันครบถ้วน ได้แก่ การตรวจพบ การส่งต่อ session เดิม การตรวจสอบฝั่ง server หลักฐานใหม่ session cookie และการทำงานต่ออย่างปลอดภัย สามกรณีแรกใช้ JavaScript จริงของผู้ให้บริการ ข้อมูลทดสอบสาธารณะ และ Siteverify endpoint อย่างเป็นทางการ

## เริ่มต้นอย่างรวดเร็ว

```sh
npm install rea-captcha
npx rea-captcha setup
npx rea-captcha doctor
npx skills add masakaai/rea-captcha --skill rea-captcha
```

ต้องใช้ Node.js 22.19+, 24.11+ หรือ 26+ หลังการยืนยัน `setup` จะสร้างการตั้งค่า Playwright/CDP ที่ตรวจทานได้ โดยไม่เขียนทับไฟล์เดิมและไม่ติดตั้ง Jet Browser

## Agent และ MCP

ชื่อทางการคือ `io.github.masakaai/rea-captcha` และคำสั่งเริ่มต้นแบบไม่ต้องตั้งค่าคือ `npx rea-captcha@0.3.0 mcp --stateless` มีเครื่องมือหกรายการ: `captcha_analyze`, `captcha_inspect`, `captcha_complete`, `captcha_handoff`, `captcha_wait` และ `captcha_resume` โดย `captcha_complete` จะทำงานใน browser เดิมหลังตรวจ policy, origin และ provider test key ที่มีเอกสารกำกับแล้วเท่านั้น

วงจรของ agent คือ `inspect → agent-action → complete → ตรวจสอบใหม่ → resume` ค่าที่ไม่ทราบ หลักฐานไม่ครบ timeout หรือผลคาดการณ์ OCR เพียงอย่างเดียวไม่อนุญาตให้ทำงานต่อ

## ขอบเขต

ใช้เฉพาะ workflow ที่เป็นเจ้าของหรือได้รับอนุญาตอย่างชัดเจน การแก้ interactive challenge ของบุคคลที่สามโดยอัตโนมัติ การสร้าง token ที่ผู้ให้บริการลงนาม การย้าย credential และการหลบเลี่ยง stealth อยู่นอกขอบเขต

[สถาปัตยกรรม](../architecture.md) · [กรณีทดสอบ](../cases.md) · [เครื่องมือ MCP](../mcp-tools.md) · [ความปลอดภัย](../../SECURITY.md) · [สัญญาอนุญาต](../../LICENSE)
