# GF Patterns — Web Hacking

Colección curada de patrones para [gf](https://github.com/tomnomnom/gf) orientada a pentesting web y bug bounty. Los patrones están organizados por tipo de vulnerabilidad y permiten filtrar URLs candidatas de listas grandes (output de `gau`, `katana`, `waybackurls`, etc.).

> Inspirado en el trabajo de [coffinxp](https://github.com/coffinxp/GFpattren). Patrones expandidos, deduplicados y curados para uso educativo.

---

## ¿Qué es gf?

`gf` es una herramienta de [tomnomnom](https://github.com/tomnomnom/gf) que aplica patrones de `grep` sobre stdin para filtrar URLs o líneas relevantes. Es ideal para reducir miles de URLs a candidatos específicos de vulnerabilidad.

**Instalación de gf:**
```bash
go install github.com/tomnomnom/gf@latest

# Copiar los patrones de este repo
mkdir -p ~/.gf
cp *.json ~/.gf/

# Activar autocompletado (zsh)
echo 'source $GOPATH/src/github.com/tomnomnom/gf/gf-completion.zsh' >> ~/.zshrc
```

---

## Patrones incluidos

| Patrón | Vulnerabilidad | Descripción |
|---|---|---|
| `xss` | XSS Reflected | URLs con parámetros típicamente reflejados en la respuesta |
| `sqli` | SQL Injection | Parámetros comunes que suelen interactuar con bases de datos |
| `sqli-error` | SQLi (error-based) | Mensajes de error de DB en el body/headers de respuesta |
| `lfi` | Local File Inclusion | Parámetros que sugieren carga de archivos del sistema |
| `ssrf` | SSRF | Params que reciben URLs o destinos de red internos |
| `ssti` | Template Injection | Parámetros que pasan contenido a motores de templates |
| `rce` | Remote Code Execution | Params relacionados con ejecución de comandos/código |
| `redirect` | Open Redirect | Parámetros de redirección que pueden ser manipulados |
| `cors` | CORS Misconfiguration | Headers de CORS en respuestas HTTP |
| `idor` | IDOR | Parámetros con identificadores de recursos (IDs, UUIDs) |
| `jwt` | JWT Issues | Tokens JWT y headers de autenticación |
| `domxss` | DOM XSS | Sinks peligrosos en JavaScript del lado cliente |
| `js-sinks` | DOM XSS (code review) | Funciones JS peligrosas (eval, innerHTML, etc.) |
| `upload-fields` | File Upload | Campos de tipo `file` en formularios HTML |
| `endpoints` | Endpoint Discovery | Extrae endpoints/rutas desde archivos JavaScript |
| `debug-pages` | Info Disclosure | Páginas de error, stack traces, debug expuesto |
| `api-keys` | Secrets in Code | Claves de API, tokens y secretos hardcodeados |
| `interestingparams` | Multi-vuln | Parámetros genéricos interesantes para múltiples vulns |
| `interestingEXT` | Info Disclosure | Extensiones de archivo sensibles (.bak, .env, .sql, etc.) |
| `secret-ext` | Secrets/Backups | Extensiones de archivos con potencial contenido sensible |
| `execs` | RCE (code review) | Funciones de ejecución en código fuente |
| `s3-buckets` | Cloud Misconfig | Patrones de buckets S3 expuestos |
| `takeovers` | Subdomain Takeover | Fingerprints de servicios vulnerables a takeover |

---

## Instalación rápida

```bash
# Clonar e instalar
git clone https://github.com/d4rkrex/GF-patterns ~/.gf-patterns
cp ~/.gf-patterns/*.json ~/.gf/
```

---

## Ejemplos de uso

```bash
# XSS: filtrar URLs con params candidatos → validar reflejos → confirmar
cat urls.txt | gf xss | uro | kxss
cat urls.txt | gf xss | uro | Gxss | dalfox pipe

# SQLi: filtrar y enviar a sqlmap
cat urls.txt | gf sqli | uro | sqlmap -m - --batch --level=3

# LFI: filtrar y probar con nuclei
cat urls.txt | gf lfi | nuclei -t /path/to/lfi-templates/

# Open Redirect: filtrar y verificar con httpx-toolkit
cat urls.txt | gf redirect | httpx-toolkit -silent -follow-redirects -mc 302,301

# SSRF: encontrar candidatos
cat urls.txt | gf ssrf | uro | qsreplace "https://your-collab-server.com"

# IDOR: listar endpoints con IDs para revisar manualmente
cat urls.txt | gf idor | uro

# Endpoints JS: extraer rutas desde archivos JS
cat js_files.txt | gf endpoints | sort -u

# Pipeline completo XSS
subfinder -d target.com -silent \
  | httpx-toolkit -silent \
  | katana -silent \
  | gf xss \
  | uro \
  | kxss
```

---

## Créditos

- Patrones base: [coffinxp/GFpattren](https://github.com/coffinxp/GFpattren)
- Herramienta `gf`: [tomnomnom/gf](https://github.com/tomnomnom/gf)
- Patrones adicionales basados en la comunidad de bug bounty y OWASP Top 10
