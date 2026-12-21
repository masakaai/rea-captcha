<p align="center"><a href="../../README.md">English</a> · <strong>Español</strong> · <a href="README_zh.md">简体中文</a></p>

# rea-captcha

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-masakaai-rea-captcha-70fd2d7e/badge.svg)](https://www.tensorblock.co/mcp/servers/github-masakaai-rea-captcha-70fd2d7e)

**Detección local de desafíos de verificación y traspaso seguro a una persona para agentes de navegador.**

[![npm](https://img.shields.io/npm/v/rea-captcha.svg)](https://www.npmjs.com/package/rea-captcha) [![MCP Registry](https://img.shields.io/badge/MCP_Registry-rea--captcha-5c6ac4.svg)](https://registry.modelcontextprotocol.io/v0.1/servers?search=io.github.masakaai%2Frea-captcha) [![skills.sh](https://skills.sh/b/masakaai/rea-captcha)](https://skills.sh/masakaai/rea-captcha/rea-captcha) [![Discord](https://img.shields.io/discord/1555850967147356162?label=Discord&logo=discord&color=5865F2)](https://discord.gg/8Ybc32NcMt)

rea-captcha evita que agentes de navegador como browser-use se queden bloqueados a mitad de una tarea por un CAPTCHA. Reutiliza la sesión Playwright/CDP que el agente ya tiene; en pruebas autorizadas o páginas propias, el agente completa la interacción y solo continúa tras obtener evidencia nueva del servidor.

Jet Browser es un adaptador opcional: no es dependencia ni runtime predeterminado. El proyecto no ofrece solver alojado, telemetría ni promesas de evasión.

## Matriz de verificación agéntica

<table align="center">
  <tr>
    <td align="center" width="50%">
      <strong>Google reCAPTCHA v2</strong><br>
      <img src="../assets/demos/recaptcha.gif" alt="Flujo de reCAPTCHA" width="100%">
    </td>
    <td align="center" width="50%">
      <strong>Cloudflare Turnstile</strong><br>
      <img src="../assets/demos/turnstile.gif" alt="Flujo de Turnstile" width="100%">
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <strong>hCaptcha</strong><br>
      <img src="../assets/demos/hcaptcha.gif" alt="Flujo de hCaptcha" width="100%">
    </td>
    <td align="center" width="50%">
      <strong>Imagen/texto propio</strong><br>
      <img src="../assets/demos/image-text.gif" alt="Flujo de imagen y texto" width="100%">
    </td>
  </tr>
</table>

Los cuatro casos verifican el recorrido protegido completo: detección, traspaso de la misma sesión, validación del servidor, evidencia nueva, cookie de sesión y reanudación segura. Los tres primeros usan JavaScript real del proveedor, credenciales públicas de prueba y sus endpoints Siteverify.

## Inicio rápido

```sh
npm install rea-captcha
npx rea-captcha setup
npx rea-captcha doctor
npx skills add masakaai/rea-captcha --skill rea-captcha
```

Requiere Node.js 22.19+, 24.11+ o 26+. `setup` crea, previa confirmación, una configuración Playwright/CDP revisable; no sobrescribe archivos ni instala Jet Browser.

## Agentes y MCP

El nombre oficial es `io.github.masakaai/rea-captcha`; el inicio sin configuración es `npx rea-captcha@0.3.0 mcp --stateless`. Expone seis herramientas: `captcha_analyze`, `captcha_inspect`, `captcha_complete`, `captcha_handoff`, `captcha_wait` y `captcha_resume`. `captcha_complete` solo actúa en el navegador existente tras validar la política, el origen y la clave de prueba documentada del proveedor.

El ciclo del agente es `inspect → agent-action → complete → verificación nueva → resume`. Datos desconocidos, evidencia incompleta, tiempos agotados o una predicción OCR aislada nunca autorizan la reanudación.

## Alcance

Solo para flujos propios o expresamente autorizados. Resolver automáticamente desafíos interactivos de terceros, generar tokens firmados por proveedores, mover credenciales o evadir protecciones queda fuera de alcance.

[Arquitectura](../architecture.md) · [Casos](../cases.md) · [Herramientas MCP](../mcp-tools.md) · [Seguridad](../../SECURITY.md) · [Licencia](../../LICENSE)
