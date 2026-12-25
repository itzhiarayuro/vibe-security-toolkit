# GitHub Secrets Dorks — VibeCoding Security Toolkit

**Generado:** 2026-12-19T17:43:45.558896  
**Scope:** `org:codwelt`  
**Total de consultas:** 44

> ⚠️ **AVISO LEGAL:** Solo para repositorios **propios** o con **autorización explícita**.
> Ejecutar **manualmente** en [github.com/search](https://github.com/search?type=code).
> No automatizar (viola TOS de GitHub y puede ser ilegal).

---

## Contexto — Hallazgos reales publicados

| Investigación | Hallazgo |
|---------------|----------|
| WIRED / RedAccess (May 2026) | ~380.000 assets públicos en Lovable/Base44/Replit/Netlify. ~40 % exponiendo datos sensibles. |
| CVE-2025-48757 (Matt Palmer) | Lovable generaba proyectos **sin RLS**. 170+ apps, 303 endpoints vulnerables. |
| securityscanner.dev (2026) | 5,5 % de 1.169 apps con críticos. Lovable 7,1 %, Bolt 7,3 %. |
| Taimur Khan | Una sola app: 16 vulnerabilidades, 6 críticas, 18.697 registros expuestos. |

---

## Consultas por categoría

### 🔴 Supabase SERVICE_ROLE key en código fuente (riesgo crítico — bypass total de RLS)
**Severidad:** CRITICAL · **CWE:** [CWE-312](https://cwe.mitre.org/data/definitions/312.html) · 6 consultas

*Contexto:* CVE-2025-48757: Lovable generaba proyectos Supabase sin RLS. Cualquier app con service_role expuesta da control total sobre la DB.

| Consulta | Abrir en GitHub |
|----------|----------------|
| `org:codwelt "service_role" filename:.env` | [🔍 Buscar](https://github.com/search?type=code&q=org:codwelt+%22service_role%22+filename:.env) |
| `org:codwelt "SUPABASE_SERVICE_ROLE_KEY" filename:.env` | [🔍 Buscar](https://github.com/search?type=code&q=org:codwelt+%22SUPABASE_SERVICE_ROLE_KEY%22+filename:.env) |
| `org:codwelt "VITE_SUPABASE_SERVICE_ROLE"` | [🔍 Buscar](https://github.com/search?type=code&q=org:codwelt+%22VITE_SUPABASE_SERVICE_ROLE%22) |
| `org:codwelt "NEXT_PUBLIC_SUPABASE" "service_role"` | [🔍 Buscar](https://github.com/search?type=code&q=org:codwelt+%22NEXT_PUBLIC_SUPABASE%22+%22service_role%22) |
| `org:codwelt "supabase_service_role_key" language:JavaScript` | [🔍 Buscar](https://github.com/search?type=code&q=org:codwelt+%22supabase_service_role_key%22+language:JavaScript) |
| `org:codwelt "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9" "service_role"` | [🔍 Buscar](https://github.com/search?type=code&q=org:codwelt+%22eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9%22+%22service_role%22) |


### 🟠 Supabase ANON key + URL expuestas (permite acceso a tablas sin RLS)
**Severidad:** HIGH · **CWE:** [CWE-312](https://cwe.mitre.org/data/definitions/312.html) · 5 consultas

*Contexto:* La anon key es pública por diseño, pero si RLS está deshabilitado, permite SELECT/INSERT/UPDATE/DELETE en todas las tablas.

| Consulta | Abrir en GitHub |
|----------|----------------|
| `org:codwelt "SUPABASE_URL" "SUPABASE_ANON_KEY" filename:.env` | [🔍 Buscar](https://github.com/search?type=code&q=org:codwelt+%22SUPABASE_URL%22+%22SUPABASE_ANON_KEY%22+filename:.env) |
| `org:codwelt "VITE_SUPABASE_URL" "VITE_SUPABASE_ANON_KEY"` | [🔍 Buscar](https://github.com/search?type=code&q=org:codwelt+%22VITE_SUPABASE_URL%22+%22VITE_SUPABASE_ANON_KEY%22) |
| `org:codwelt "NEXT_PUBLIC_SUPABASE_URL" "NEXT_PUBLIC_SUPABASE_ANON_KEY"` | [🔍 Buscar](https://github.com/search?type=code&q=org:codwelt+%22NEXT_PUBLIC_SUPABASE_URL%22+%22NEXT_PUBLIC_SUPABASE_ANON_KEY%22) |
| `org:codwelt "supabaseUrl" "supabaseKey" language:JavaScript` | [🔍 Buscar](https://github.com/search?type=code&q=org:codwelt+%22supabaseUrl%22+%22supabaseKey%22+language:JavaScript) |
| `org:codwelt "supabase.co" "eyJ" language:JavaScript` | [🔍 Buscar](https://github.com/search?type=code&q=org:codwelt+%22supabase.co%22+%22eyJ%22+language:JavaScript) |


### 🔴 Claves secretas de Stripe (sk_live_ o sk_test_) en código fuente
**Severidad:** CRITICAL · **CWE:** [CWE-312](https://cwe.mitre.org/data/definitions/312.html) · 5 consultas

*Contexto:* Casos reportados: sk_live_ hardcodeada en bundle frontend de apps Vibe Coded.

| Consulta | Abrir en GitHub |
|----------|----------------|
| `org:codwelt "sk_live_" filename:.env` | [🔍 Buscar](https://github.com/search?type=code&q=org:codwelt+%22sk_live_%22+filename:.env) |
| `org:codwelt "STRIPE_SECRET_KEY" filename:.env` | [🔍 Buscar](https://github.com/search?type=code&q=org:codwelt+%22STRIPE_SECRET_KEY%22+filename:.env) |
| `org:codwelt "sk_live_" language:JavaScript` | [🔍 Buscar](https://github.com/search?type=code&q=org:codwelt+%22sk_live_%22+language:JavaScript) |
| `org:codwelt "sk_test_" "STRIPE" filename:.env` | [🔍 Buscar](https://github.com/search?type=code&q=org:codwelt+%22sk_test_%22+%22STRIPE%22+filename:.env) |
| `org:codwelt "STRIPE_SECRET" NOT "pk_"` | [🔍 Buscar](https://github.com/search?type=code&q=org:codwelt+%22STRIPE_SECRET%22+NOT+%22pk_%22) |


### 🔴 API keys de LLMs (OpenAI, Anthropic, xAI, Google AI)
**Severidad:** CRITICAL · **CWE:** [CWE-312](https://cwe.mitre.org/data/definitions/312.html) · 7 consultas

*Contexto:* Hallazgos reportados: OPENAI_API_KEY hardcodeada en frontend de apps generadas con Bolt y Lovable. Impacto: facturas ilimitadas y acceso a datos.

| Consulta | Abrir en GitHub |
|----------|----------------|
| `org:codwelt "OPENAI_API_KEY" filename:.env` | [🔍 Buscar](https://github.com/search?type=code&q=org:codwelt+%22OPENAI_API_KEY%22+filename:.env) |
| `org:codwelt "sk-proj-" language:JavaScript` | [🔍 Buscar](https://github.com/search?type=code&q=org:codwelt+%22sk-proj-%22+language:JavaScript) |
| `org:codwelt "sk-proj-" filename:.env` | [🔍 Buscar](https://github.com/search?type=code&q=org:codwelt+%22sk-proj-%22+filename:.env) |
| `org:codwelt "ANTHROPIC_API_KEY" filename:.env` | [🔍 Buscar](https://github.com/search?type=code&q=org:codwelt+%22ANTHROPIC_API_KEY%22+filename:.env) |
| `org:codwelt "GOOGLE_AI_API_KEY" filename:.env` | [🔍 Buscar](https://github.com/search?type=code&q=org:codwelt+%22GOOGLE_AI_API_KEY%22+filename:.env) |
| `org:codwelt "XAI_API_KEY" filename:.env` | [🔍 Buscar](https://github.com/search?type=code&q=org:codwelt+%22XAI_API_KEY%22+filename:.env) |
| `org:codwelt "OPENAI_API_KEY" NOT "your_" NOT "placeholder" NOT "example"` | [🔍 Buscar](https://github.com/search?type=code&q=org:codwelt+%22OPENAI_API_KEY%22+NOT+%22your_%22+NOT+%22placeholder%22+NOT+%22example%22) |


### 🟠 Archivos .env completos expuestos en repositorios públicos
**Severidad:** HIGH · **CWE:** [CWE-538](https://cwe.mitre.org/data/definitions/538.html) · 5 consultas

*Contexto:* Patrones frecuentes en apps Vibe Coded: .env, .env.local, .env.production commiteados por error.

| Consulta | Abrir en GitHub |
|----------|----------------|
| `org:codwelt filename:.env "DATABASE_URL"` | [🔍 Buscar](https://github.com/search?type=code&q=org:codwelt+filename:.env+%22DATABASE_URL%22) |
| `org:codwelt filename:.env.local "SUPABASE"` | [🔍 Buscar](https://github.com/search?type=code&q=org:codwelt+filename:.env.local+%22SUPABASE%22) |
| `org:codwelt filename:.env.production "SECRET"` | [🔍 Buscar](https://github.com/search?type=code&q=org:codwelt+filename:.env.production+%22SECRET%22) |
| `org:codwelt filename:.env "API_KEY" NOT ".env.example"` | [🔍 Buscar](https://github.com/search?type=code&q=org:codwelt+filename:.env+%22API_KEY%22+NOT+%22.env.example%22) |
| `org:codwelt filename:.env "PASSWORD" NOT "example" NOT "test"` | [🔍 Buscar](https://github.com/search?type=code&q=org:codwelt+filename:.env+%22PASSWORD%22+NOT+%22example%22+NOT+%22test%22) |


### 🟠 Claves de Firebase / Google Cloud en código fuente
**Severidad:** HIGH · **CWE:** [CWE-312](https://cwe.mitre.org/data/definitions/312.html) · 5 consultas

*Contexto:* Firebase apiKey expuesta en frontend (común en apps React + Firebase).

| Consulta | Abrir en GitHub |
|----------|----------------|
| `org:codwelt "AIzaSy" filename:firebaseConfig.js` | [🔍 Buscar](https://github.com/search?type=code&q=org:codwelt+%22AIzaSy%22+filename:firebaseConfig.js) |
| `org:codwelt "apiKey" "authDomain" "projectId" language:JavaScript` | [🔍 Buscar](https://github.com/search?type=code&q=org:codwelt+%22apiKey%22+%22authDomain%22+%22projectId%22+language:JavaScript) |
| `org:codwelt "FIREBASE_SERVICE_ACCOUNT" filename:.env` | [🔍 Buscar](https://github.com/search?type=code&q=org:codwelt+%22FIREBASE_SERVICE_ACCOUNT%22+filename:.env) |
| `org:codwelt "firebase" "private_key" filename:.json` | [🔍 Buscar](https://github.com/search?type=code&q=org:codwelt+%22firebase%22+%22private_key%22+filename:.json) |
| `org:codwelt "AIzaSy" "storageBucket" language:TypeScript` | [🔍 Buscar](https://github.com/search?type=code&q=org:codwelt+%22AIzaSy%22+%22storageBucket%22+language:TypeScript) |


### 🟠 Otros secretos frecuentes (AWS, SendGrid, JWT secrets, etc.)
**Severidad:** HIGH · **CWE:** [CWE-312](https://cwe.mitre.org/data/definitions/312.html) · 6 consultas

*Contexto:* Patrones encontrados en auditorías públicas de apps Vibe Coded.

| Consulta | Abrir en GitHub |
|----------|----------------|
| `org:codwelt "AWS_SECRET_ACCESS_KEY" filename:.env` | [🔍 Buscar](https://github.com/search?type=code&q=org:codwelt+%22AWS_SECRET_ACCESS_KEY%22+filename:.env) |
| `org:codwelt "SENDGRID_API_KEY" filename:.env` | [🔍 Buscar](https://github.com/search?type=code&q=org:codwelt+%22SENDGRID_API_KEY%22+filename:.env) |
| `org:codwelt "JWT_SECRET" filename:.env NOT "example"` | [🔍 Buscar](https://github.com/search?type=code&q=org:codwelt+%22JWT_SECRET%22+filename:.env+NOT+%22example%22) |
| `org:codwelt "PRIVATE_KEY" "-----BEGIN" filename:.env` | [🔍 Buscar](https://github.com/search?type=code&q=org:codwelt+%22PRIVATE_KEY%22+%22-----BEGIN%22+filename:.env) |
| `org:codwelt "DATABASE_URL" "postgres://" filename:.env` | [🔍 Buscar](https://github.com/search?type=code&q=org:codwelt+%22DATABASE_URL%22+%22postgres://%22+filename:.env) |
| `org:codwelt "TWILIO_AUTH_TOKEN" filename:.env` | [🔍 Buscar](https://github.com/search?type=code&q=org:codwelt+%22TWILIO_AUTH_TOKEN%22+filename:.env) |


### 🟠 Secretos en repos de apps generadas con plataformas Vibe Coding
**Severidad:** HIGH · **CWE:** [CWE-312](https://cwe.mitre.org/data/definitions/312.html) · 5 consultas

*Contexto:* Patrones específicos de Lovable, Bolt, Replit. WIRED May-2026: ~380.000 assets públicos, ~40 % exponiendo datos sensibles.

| Consulta | Abrir en GitHub |
|----------|----------------|
| `org:codwelt "lovable" "SUPABASE_SERVICE_ROLE" filename:.env` | [🔍 Buscar](https://github.com/search?type=code&q=org:codwelt+%22lovable%22+%22SUPABASE_SERVICE_ROLE%22+filename:.env) |
| `org:codwelt "bolt" "OPENAI_API_KEY" filename:.env` | [🔍 Buscar](https://github.com/search?type=code&q=org:codwelt+%22bolt%22+%22OPENAI_API_KEY%22+filename:.env) |
| `org:codwelt "replit" "DATABASE_URL" filename:.env` | [🔍 Buscar](https://github.com/search?type=code&q=org:codwelt+%22replit%22+%22DATABASE_URL%22+filename:.env) |
| `org:codwelt "vite.config" "VITE_" "SECRET" language:TypeScript` | [🔍 Buscar](https://github.com/search?type=code&q=org:codwelt+%22vite.config%22+%22VITE_%22+%22SECRET%22+language:TypeScript) |
| `org:codwelt "lovable-tagger" "service_role" language:JavaScript` | [🔍 Buscar](https://github.com/search?type=code&q=org:codwelt+%22lovable-tagger%22+%22service_role%22+language:JavaScript) |


---

## Herramientas recomendadas para análisis local

*Para repositorios que ya tienes clonados (propios o autorizados):*

| Herramienta | Descripción |
|-------------|-------------|
| [gitleaks](https://github.com/gitleaks/gitleaks) | Escáner de secretos en Git history |
| [trufflehog](https://github.com/trufflesecurity/trufflehog) | Detecta secretos en repos y pipelines CI/CD |
| [git-secrets](https://github.com/awslabs/git-secrets) | Previene commits con secretos (AWS) |
| [vibe-scanner](https://github.com/search?q=vibe-scanner) | Auditoría específica de apps Vibe Coded |
| [rlsgate](https://github.com/search?q=rlsgate) | Verifica políticas RLS de Supabase |

---

## Flujo de Responsible Disclosure si encuentras algo ajeno

1. **No accedas** al sistema (aunque la clave funcione)
2. **Documenta** solo con captura de pantalla del repositorio público
3. **Notifica** al propietario: `security@empresa.com` o DM en GitHub
4. **Espera** 90 días antes de cualquier divulgación pública
5. Usa las plantillas del toolkit: `python3 notification_templates.py`

---

*Generado con VibeCoding Security Toolkit — 2026-12-19*