# TODO Alkalmazás Nemzetköziesítéssel (i18n)

## 📋 Projekt Leírás

Ez egy teljes körű TODO alkalmazás Vue 3 frontend-del és Laravel backend-del, amely bemutatja a **Vue I18n** könyvtár használatát többnyelvű webalkalmazások készítéséhez.

## 🌍 Nemzetköziesítés (Internationalization - i18n)

Az alkalmazás **magyar** 🇭🇺 és **angol** 🇬🇧 nyelveket támogat.

### Mi az i18n?

Az **internationalization** (röviden i18n - 18 betű van az "i" és "n" között) a szoftverek többnyelvűvé tételének folyamata. Ez lehetővé teszi, hogy az alkalmazás különböző nyelveken jelenjen meg anélkül, hogy a forráskódot át kellene írni.

### Használt technológia: Vue I18n

A **Vue I18n** a Vue.js hivatalos nemzetköziesítési pluginja, amely:
- ✅ Egyszerű fordítási kulcsokat használ
- ✅ Többes számok kezelését támogatja (pluralization)
- ✅ Dátum és szám formázást kínál
- ✅ Reaktív nyelvváltást biztosít

## 🚀 Funkciók

### 1. Nyelvváltó gombok
A fejlécben két gomb található:
- **🇭🇺 HU** - Magyar nyelvre vált
- **🇬🇧 EN** - Angol nyelvre vált

Az aktív nyelv **kék háttérrel és vastag betűvel** van kiemelve.

### 2. Nyelvváltó Select
Lenyíló lista a jobb felső sarokban, amely lehetővé teszi:
- Gyors nyelvváltást
- Könnyen bővíthető további nyelvekkel
- Tisztább UI sok nyelv esetén

### 3. Többes számok (Pluralization)
Az alkalmazás automatikusan kezeli a többes számokat:

**Angol:**
- 0 → "no tasks"
- 1 → "1 task"
- 2+ → "2 tasks", "5 tasks"

**Magyar:**
- Minden esetben: "0 feladat", "1 feladat", "5 feladat"

## 📂 Projekt Struktúra

```
frontend/
├── src/
│   ├── i18n.js              # i18n konfiguráció és fordítások
│   ├── components/
│   │   └── Header.vue       # Nyelvváltó UI elemek
│   └── views/
│       └── todos/
│           └── TodoList.vue # Pluralization példa
```

## 🔧 i18n Konfiguráció

A [frontend/src/i18n.js](frontend/src/i18n.js) fájl tartalmazza:

```javascript
import { createI18n } from 'vue-i18n'

const i18n = createI18n({
  locale: 'hu',              // Alapértelmezett nyelv
  fallbackLocale: 'en',      // Tartalék nyelv
  messages: {
    en: { /* angol fordítások */ },
    hu: { /* magyar fordítások */ }
  }
})
```

### Használat komponensekben

#### Template-ben:
```vue
<template>
  <h1>{{ $t('todo.title') }}</h1>
  <input :placeholder="$t('todo.newTodoPlaceholder')" />
</template>
```

#### Script-ben (Composition API):
```vue
<script setup>
import { useI18n } from 'vue-i18n'

const { t, locale } = useI18n()

// Fordítás használata
const title = t('todo.title')

// Nyelvváltás
locale.value = 'en'
</script>
```

#### Pluralization:
```vue
<!-- i18n.js -->
taskCount: 'no tasks | {n} task | {n} tasks'

<!-- komponensben -->
{{ $t('todo.taskCount', count, { n: count }) }}
```

## 🛠️ Telepítés és Futtatás

### Előfeltételek
- Docker és Docker Compose
- Node.js (ha lokálisan futtatod)

### Docker-rel (ajánlott)
```bash
bash start.sh
```

### Lokálisan (csak frontend)
```bash
cd frontend
npm install
npm run dev
```

Az alkalmazás elérhető lesz: `http://localhost:5173`

## 📚 Fordítási Kulcsok Struktúrája

```javascript
messages: {
  en: {
    nav: {
      todos: 'Todos',
      profile: 'Profile',
      contact: 'Contact'
    },
    todo: {
      title: 'TODO',
      loading: 'Loading...',
      newTodoPlaceholder: 'Add new task...',
      taskCount: 'no tasks | {n} task | {n} tasks'
    },
    profile: { ... },
    contact: { ... }
  }
}
```

## 🎯 Tanulási Célok

Ez a projekt bemutatja:
1. ✅ Vue I18n telepítése és konfigurálása
2. ✅ Fordítási kulcsok hierarchikus struktúrája
3. ✅ `$t()` függvény használata template-ben
4. ✅ `useI18n()` composable használata script-ben
5. ✅ Nyelvváltó UI elemek készítése (gombok, select)
6. ✅ Aktív nyelv vizuális jelzése
7. ✅ Pluralization (többes számok) kezelése
8. ✅ Reaktív nyelvváltás

## 📖 Dokumentáció

- [Vue I18n Official Docs](https://vue-i18n.intlify.dev/)
- [Pluralization Guide](https://vue-i18n.intlify.dev/guide/essentials/pluralization.html)
- [Composition API](https://vue-i18n.intlify.dev/guide/advanced/composition.html)

## 👤 Szerző

SzmrLevee

## 📝 Licenc

MIT
