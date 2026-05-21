# 📊 Analisi Tecnica - App Presenze con Geolocalizzazione

**Documento di Analisi** | **Data**: 21 Maggio 2026 | **Versione**: 1.0

---

## 📋 Indice

1. [Panoramica](#panoramica)
2. [Architettura](#architettura)
3. [Stack Tecnologico](#stack-tecnologico)
4. [API & Endpoints](#api--endpoints)
5. [Database](#database)
6. [Sicurezza](#sicurezza)
7. [Deployment](#deployment)
8. [Checklist di Produzione](#checklist-di-produzione)

---

## Panoramica

### Descrizione Progetto
**App Presenze con Geolocalizzazione** è una soluzione fullstack completa per la gestione delle presenze di dipendenti di un'azienda (Afimpianti). 

L'applicazione fornisce:
- **Tracciamento GPS** in tempo reale della posizione dei dipendenti
- **Check-in/Check-out** automatico con registrazione della posizione
- **Calcolo automatico** delle ore lavorate
- **Dashboard admin** per monitoraggio e gestione
- **Sistema di autenticazione** sicuro con JWT

### Obiettivi
✓ Monitorare le presenze dei dipendenti  
✓ Tracciare la geolocalizzazione per verifiche di conformità  
✓ Automatizzare il calcolo delle ore lavorate  
✓ Fornire report dettagliati sulle presenze  
✓ Gestire i dipendenti da parte dell'amministrazione  

---

## Architettura

### Modello Client-Server

```
┌─────────────────────┐
│  Frontend (React)   │
│  - UI Responsive    │
│  - Geolocation API  │
│  - LocalStorage     │
└──────────┬──────────┘
           │ HTTP/REST API
           │
┌──────────▼──────────┐
│  Backend (Express)  │
│  - API Routes       │
│  - Business Logic   │
│  - Authentication   │
└──────────┬──────────┘
           │ Mongoose
           │
┌──────────▼──────────┐
│  MongoDB Database   │
│  - Collections      │
│  - Indexes          │
└─────────────────────┘
```

### Flusso Applicativo

#### Per Dipendente
1. **Login** → Autenticazione JWT
2. **Check-in** → Richiesta GPS + Registrazione
3. **Tracking** → Aggiornamento posizione ogni minuto
4. **Pausa Pranzo** → Registrazione pause (opzionale)
5. **Check-out** → Richiesta GPS + Calcolo ore
6. **Report** → Visualizzazione presenze

#### Per Admin
1. **Login** → Autenticazione JWT
2. **Gestione Dipendenti** → CRUD utenti
3. **Visualizzazione Presenze** → Report con filtri
4. **Configurazione** → Raggio GPS, orari
5. **Reset Password** → Supporto dipendenti
6. **Export Dati** → Report per analisi

---

## Stack Tecnologico

### Backend (Node.js + Express)

| Componente | Versione | Ruolo |
|-----------|----------|-------|
| **Node.js** | v16+ | Runtime JavaScript |
| **Express** | 4.18.2 | Framework web |
| **MongoDB** | 7.0 | Database NoSQL |
| **Mongoose** | 7.0.0 | ODM per MongoDB |
| **JWT** | 9.0.0 | Token authentication |
| **bcryptjs** | 2.4.3 | Password hashing |
| **CORS** | 2.8.5 | Cross-Origin Requests |
| **Nodemailer** | 8.0.7 | Email sending |
| **dotenv** | 16.0.3 | Environment variables |

### Frontend (React + Vite)

| Componente | Versione | Ruolo |
|-----------|----------|-------|
| **React** | 18+ | UI Framework |
| **Vite** | 5.0+ | Build Tool |
| **Axios** | Latest | HTTP Client |
| **Geolocation API** | Native | GPS Browser |
| **CSS** | CSS3 | Styling |
| **LocalStorage** | Native | Client State |

### Infrastructure

| Componente | Uso |
|-----------|-----|
| **Docker** | Containerizzazione (opzionale) |
| **Docker Compose** | Orchestrazione (MongoDB + Backend) |
| **npm/yarn** | Package Manager |
| **MongoDB Atlas** | Cloud Database (opzionale) |

---

## API & Endpoints

### Autenticazione

#### POST `/api/auth/login`
Effettua il login e ottiene JWT token.

**Request:**
```json
{
  "email": "user@afimpianti.eu",
  "password": "password123"
}
```

**Response (200):**
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "utente": {
    "id": "507f1f77bcf86cd799439011",
    "email": "user@afimpianti.eu",
    "nome": "Mario",
    "cognome": "Rossi",
    "ruolo": "dipendente"
  }
}
```

#### POST `/api/auth/registra-dipendente`
Registra un nuovo dipendente (solo Admin).

**Headers Required:**
- `Authorization: Bearer {token}`

**Request:**
```json
{
  "email": "newuser@afimpianti.eu",
  "nome": "Luca",
  "cognome": "Bianchi",
  "password": "password123"
}
```

---

### Presenze

#### POST `/api/presenze/check-in`
Effettua il check-in con coordinate GPS.

**Request:**
```json
{
  "latitudine": 45.4642,
  "longitudine": 9.1900,
  "precisione": 25.5
}
```

**Response (200):**
```json
{
  "messaggio": "Check-in effettuato",
  "presenza": {
    "_id": "507f1f77bcf86cd799439012",
    "utente": "507f1f77bcf86cd799439011",
    "dataGiorno": "2026-05-21T00:00:00.000Z",
    "orarioEntrata": "2026-05-21T09:30:45.123Z",
    "gpsEntrata": {
      "latitudine": 45.4642,
      "longitudine": 9.1900,
      "precisione": 25.5
    },
    "tracking": [{
      "timestamp": "2026-05-21T09:30:45.123Z",
      "latitudine": 45.4642,
      "longitudine": 9.1900
    }]
  }
}
```

#### POST `/api/presenze/check-out`
Effettua il check-out con coordinate GPS e calcola ore lavorate.

#### POST `/api/presenze/tracking`
Aggiorna la posizione GPS durante il lavoro (chiamato ogni minuto).

#### GET `/api/presenze/oggi`
Ottiene la presenza di oggi dell'utente loggato.

#### GET `/api/presenze/report?dataInizio=2026-05-01&dataFine=2026-05-31`
Ottiene report presenze per range di date.

---

### Admin - Gestione Dipendenti

#### GET `/api/admin/utenti`
Ottiene lista di tutti i dipendenti.

**Response (200):**
```json
[
  {
    "_id": "507f1f77bcf86cd799439011",
    "email": "mario.rossi@afimpianti.eu",
    "nome": "Mario",
    "cognome": "Rossi",
    "ruolo": "dipendente",
    "dataRegistrazione": "2026-05-14T10:00:00.000Z"
  }
]
```

#### GET `/api/admin/presenze/:utenteId?dataInizio=...&dataFine=...`
Ottiene presenze di uno specifico dipendente.

#### PUT `/api/admin/utenti/:id/reset-password`
Reimposta la password di un dipendente.

**Request:**
```json
{
  "nuovaPassword": "newpassword123"
}
```

#### DELETE `/api/admin/utenti/:id`
Elimina un dipendente e tutte le sue presenze.

---

### Admin - Configurazione

#### POST `/api/admin/config`
Configura il raggio geografico di lavoro.

**Request:**
```json
{
  "latitudineRiferimento": 45.4642,
  "longitudineRiferimento": 9.1900,
  "raggioMetri": 500,
  "oraInizio": "09:00",
  "oraFine": "17:30"
}
```

#### GET `/api/admin/config`
Ottiene la configurazione corrente.

---

## Database

### Schemi MongoDB

#### Collection: `users`

```javascript
{
  _id: ObjectId,
  email: String (unique, required),
  nome: String,
  cognome: String,
  password: String (bcrypt hash),
  ruolo: String enum ['admin', 'dipendente'],
  registratoDa: ObjectId (ref User),
  dataRegistrazione: Date (default: now),
  resetPasswordRichiesto: Boolean (default: false),
  dataRichiestaReset: Date,
  codiceVerifica: String,
  codiceVerificaScadenza: Date
}
```

#### Collection: `presenzas`

```javascript
{
  _id: ObjectId,
  utente: ObjectId (ref User, required),
  dataGiorno: Date (required),
  orarioEntrata: Date,
  orarioUscita: Date,
  pausaPranzoInizio: Date,
  pausaPranzoFine: Date,
  gpsEntrata: {
    latitudine: Number,
    longitudine: Number,
    precisione: Number
  },
  gpsUscita: {
    latitudine: Number,
    longitudine: Number,
    precisione: Number
  },
  tracking: [{
    timestamp: Date,
    latitudine: Number,
    longitudine: Number
  }],
  oreLavorate: Number,
  statoPresenza: String enum ['in_sede', 'fuori_sede'],
  createdAt: Date (default: now)
}
```

#### Collection: `configs`

```javascript
{
  _id: ObjectId,
  latitudineRiferimento: Number,
  longitudineRiferimento: Number,
  raggioMetri: Number (default: 100),
  oraInizio: String,
  oraFine: String
}
```

#### Collection: `clientes`

```javascript
{
  _id: ObjectId,
  ragioneSociale: String (required, unique),
  indirizzo: String,
  telefono: String,
  email: String,
  note: String,
  attivo: Boolean (default: true),
  createdAt: Date (default: now)
}
```

#### Collection: `rapportinos`

```javascript
{
  _id: ObjectId,
  utente: ObjectId (ref User, required),
  data: Date (required),
  mezzoUsato: String,
  autista: String,
  oraCompilazione: String,
  luogo: String,
  voci: [{
    cliente: ObjectId (ref Cliente, required),
    tipoLavorazione: String (required),
    descrizione: String,
    ore: Number
  }],
  note: String,
  createdAt: Date (default: now),
  updatedAt: Date (default: now)
}
```

#### Collection: `mezzos`

```javascript
{
  _id: ObjectId,
  nome: String (required, unique),
  createdAt: Date (default: now)
}
```

### Indexes Consigliati

```javascript
// users
db.users.createIndex({ email: 1 })
db.users.createIndex({ ruolo: 1 })

// presenzas
db.presenzas.createIndex({ utente: 1, dataGiorno: 1 })
db.presenzas.createIndex({ dataGiorno: 1 })

// rapportinos
db.rapportinos.createIndex({ utente: 1, data: 1 })
db.rapportinos.createIndex({ data: 1 })

// configs
db.configs.createIndex({ _id: 1 })
```

---

## Sicurezza

### Implementazioni Attuali

#### 1. Password Hashing
- **Libreria**: bcryptjs v2.4.3
- **Salt Rounds**: 10
- **Metodo**: Salting + Hashing

```javascript
const hashPassword = await bcrypt.hash(password, 10);
const isValid = await bcrypt.compare(inputPassword, hashPassword);
```

#### 2. JWT Authentication
- **Token Expiry**: 24 ore
- **Secret Key**: Configurabile via `.env`
- **Header**: `Authorization: Bearer {token}`

```javascript
const token = jwt.sign(
  { id: user._id, email: user.email, ruolo: user.ruolo },
  JWT_SECRET,
  { expiresIn: '24h' }
);
```

#### 3. CORS Protection
- **Configurato** per accettare richieste solo da Frontend URL specificato
- **Credentials**: Abilitate per sessioni persistenti

```javascript
app.use(cors({
  origin: process.env.FRONTEND_URL || 'http://localhost:5173',
  credentials: true
}));
```

#### 4. Role-Based Access Control (RBAC)
- **Middleware**: `soloAdmin` verifica `ruolo === 'admin'`
- **Endpoints Protetti**: Tutte le operazioni admin richiedono autenticazione + ruolo admin

#### 5. Input Validation
- Validazione sul backend per email, password, coordinate GPS
- Protezione contro injection attacks

---

### ⚠️ Raccomandazioni Produzione

#### 1. Cambio Credenziali
```env
# PRIMA (Development)
JWT_SECRET=afimpianti-secret-key-2026
ADMIN_PASSWORD=admin123

# DOPO (Production)
JWT_SECRET=your-super-secret-key-with-32-chars-minimum
# Changepassword per admin in database direttamente
```

#### 2. HTTPS/SSL
```javascript
// Usa certificati SSL/TLS in produzione
// Redireziona HTTP → HTTPS
// Configura HSTS (HTTP Strict-Transport-Security)
app.use((req, res, next) => {
  if (process.env.NODE_ENV === 'production') {
    if (req.header('x-forwarded-proto') !== 'https') {
      res.redirect(`https://${req.header('host')}${req.url}`);
    }
  }
  next();
});
```

#### 3. Rate Limiting
```javascript
const rateLimit = require('express-rate-limit');
const limiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 minuti
  max: 100, // limite di 100 richieste per IP
  message: 'Troppi tentativi, riprova più tardi'
});

app.use('/api/', limiter);
app.use('/api/auth/login', rateLimit({ max: 5 })); // Più restrittivo per login
```

#### 4. 2FA (Two-Factor Authentication)
Implementare autenticazione a due fattori per account admin:
- SMS OTP
- Email OTP
- Authenticator app (TOTP)

#### 5. Audit Logging
```javascript
// Log tutte le operazioni sensibili
const auditLog = (action, userId, details) => {
  console.log(`[AUDIT] ${new Date().toISOString()} - Action: ${action}, User: ${userId}, Details: ${JSON.stringify(details)}`);
  // Salvare in MongoDB per analisi storica
};
```

#### 6. Database Encryption
- Abilita encryption at rest in MongoDB
- Usa connection string SSL in MongoDB Atlas
- Encryption dei dati sensibili (coordinate GPS, password)

#### 7. Backup & Disaster Recovery
```bash
# Backup periodico di MongoDB
mongodump --uri="mongodb+srv://user:pass@cluster.mongodb.net/presenze_app" \
          --out=/backups/$(date +%Y%m%d)

# Restore da backup
mongorestore --uri="mongodb+srv://user:pass@cluster.mongodb.net" \
             /backups/20260521/
```

---

## Deployment

### Option 1: Docker & Docker Compose (Recommended)

**Dockerfile** (Backend)
```dockerfile
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install --production
COPY server.js .
EXPOSE 5001
CMD ["npm", "start"]
```

**docker-compose.yml**
```yaml
version: '3.8'
services:
  mongodb:
    image: mongo:7.0
    ports:
      - "27017:27017"
    volumes:
      - mongo_data:/data/db
    environment:
      MONGO_INITDB_DATABASE: presenze_app

  backend:
    build: .
    ports:
      - "5001:5001"
    depends_on:
      - mongodb
    environment:
      MONGODB_URI: mongodb://mongodb:27017/presenze_app
      JWT_SECRET: your-secret-key
      PORT: 5001
    volumes:
      - .:/app
```

**Avvio:**
```bash
docker-compose up -d
```

### Option 2: Heroku (Backend)

```bash
heroku login
heroku create presenze-app
heroku config:set MONGODB_URI=mongodb+srv://...
heroku config:set JWT_SECRET=your-secret-key
git push heroku main
```

### Option 3: Vercel (Frontend)

```bash
npm install -g vercel
cd presenze-frontend
vercel
```

Configure `.env.production`:
```env
REACT_APP_API_URL=https://presenze-api.herokuapp.com/api
```

### Option 4: AWS / Azure / DigitalOcean

1. Build Docker image
2. Push a container registry (ECR, ACR, DigitalOcean Registry)
3. Deploy con orchestrazione (ECS, App Service, DigitalOcean Apps)
4. Configura load balancer + auto-scaling

---

## Checklist di Produzione

### Pre-Launch

- [ ] Cambio `JWT_SECRET` in `.env`
- [ ] Cambio password admin di default
- [ ] Abilita HTTPS/SSL con certificati validi
- [ ] Configura MongoDB con autenticazione forte
- [ ] Implementa backup automatico database
- [ ] Implementa rate limiting API
- [ ] Abilita logging e monitoring
- [ ] Configura CORS in modo restrittivo
- [ ] Testa tutte le API endpoint
- [ ] Test di penetration (sicurezza)

### Infrastructure

- [ ] Setup CI/CD pipeline (GitHub Actions, GitLab CI)
- [ ] Configura monitoring (Datadog, New Relic, CloudWatch)
- [ ] Configura alerting per down-time
- [ ] Setup logging centralizzato (ELK, Splunk)
- [ ] Configura auto-scaling basato su CPU/memoria
- [ ] Backup giornalieri con retention policy

### Performance

- [ ] Testa carico massimo (load testing)
- [ ] Ottimizza database queries (indexes, explain plan)
- [ ] Abilita caching (Redis per sessioni)
- [ ] Compressioneresponse (gzip)
- [ ] Ottimizza assets frontend (bundle size, lazy loading)

### Compliance & Legal

- [ ] Privacy policy (GDPR)
- [ ] Terms of service
- [ ] Data retention policy
- [ ] Right to be forgotten (GDPR)
- [ ] Audit trail per tracciamento dati

---

## Conclusioni

L'**App Presenze con Geolocalizzazione** è una soluzione robusta e completa per la gestione delle presenze aziendali. 

### Punti Forti
✅ Architettura moderna (MERN-like stack)  
✅ Sicurezza implementata (JWT, bcrypt, CORS)  
✅ Scalabile e containerizzabile  
✅ API well-designed e RESTful  
✅ Database schema normalizzato  

### Aree di Miglioramento
⚠️ Implementare 2FA per admin  
⚠️ Aggiungere rate limiting  
⚠️ Implementare audit logging completo  
⚠️ Aggiungere test suite (Jest, Supertest)  
⚠️ Migliorare error handling e validation  

### Prossimi Step
1. Deploy in produzione con Docker
2. Implementare monitoring & alerting
3. Setup CI/CD pipeline
4. Aggiungere test automatizzati
5. Implementare feature di export dati (Excel, PDF)

---

**Documento preparato**: 21 Maggio 2026  
**Versione**: 1.0  
**Autore**: Afimpianti  
**Email**: antonelli@afimpianti.eu