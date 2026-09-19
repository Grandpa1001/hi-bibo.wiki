# Milestone Raport

Strona zbierająca podsumowania testów po każdym milestone.

## Spis milestones

| Milestone | Wersje | Okres | Issues | Status |
|-----------|--------|-------|--------|--------|
| [V1.3 — Test Round 1](https://github.com/Grandpa1001/hi-bibo/milestone/1) | V1.0 → V1.3 | 13–18.09.2026 | 3 zamknięte | ✅ Closed |

---

## V1.3 — Test Round 1

**Okres:** 13–18 września 2026 · **Wersje:** V1.0 → V1.3 · **Milestone:** [V1.3 — Test Round 1](https://github.com/Grandpa1001/hi-bibo/milestone/1)

**Issues zamknięte w tym milestone:**
- [✅ #1 — Połączenie pamięci Bibo z cronami (memory-cron bridge)](https://github.com/Grandpa1001/hi-bibo/issues/1) 
- [✅ #9 — Dwujęzyczne README z przełącznikiem PL/EN](https://github.com/Grandpa1001/hi-bibo/issues/9)
- [✅ #13 — Fix proporcji oddechów + mechanizm anty-ciszy](https://github.com/Grandpa1001/hi-bibo/issues/13)

---

### 1. Instalacja i konfiguracja — chaotyczna

Pierwsze uruchomienie wymagało wielu prób. Brak jednego spójnego konfiguratora — ścieżki hardcodowane, brain.json trzeba było ręcznie przerabiać przy każdym update (migracja 1.0→1.2 bez migration script). Setup.py pojawił się dopiero w V1.2.

→ [#11 Onboarding — kwestionariusz po instalacji](https://github.com/Grandpa1001/hi-bibo/issues/11) 
→ [#18 Migration script — backward compatibility brain.json](https://github.com/Grandpa1001/hi-bibo/issues/18) 

### 2. Architektura crona — źle zaprojektowana na starcie

W V1.0 cron sam generował wiadomości — każdy oddech = nowy kontekst, zero pamięci rozmowy. Dopiero T001 naprawił fundamenty (cron = budzik, session = mózg). Wyniki testów z V1.0–V1.1 przez to niewiarygodne.

→ [✅ #1](https://github.com/Grandpa1001/hi-bibo/issues/1) 

### 3. Thinking mode leak — krytyczny bug UX

Bibo wysyłał userowi wewnętrzne przemyślenia (OBSERVE/THINK/WAIT/MESSAGE) zamiast naturalnej wiadomości. Brak warstwy walidacji outputu — cokolwiek model wypluł, leciało na Telegram bez filtra.

→ [#14 Output sanitization — walidacja wiadomości przed wysyłką](https://github.com/Grandpa1001/hi-bibo/issues/14) 

### 4. Brak onboardingu → mirrorowanie stylu usera

Bez pytań startowych bibo nie miał bazy osobowości. Kopiował styl komunikacji usera. User piszący niejasno dostawał niejasne odpowiedzi. Partner powinien mieć własny styl — czytelny niezależnie od tego jak pisze user.

→ [#11 Onboarding — kwestionariusz po instalacji](https://github.com/Grandpa1001/hi-bibo/issues/11) 

### 5. Częstotliwość kontaktu — dwie skrajności

V1.0–V1.2: raz dziennie = za mało na adaptację, kontakt się urywał, brak uzysku. V1.3: za często + bez treści = spam i poczucie bycia śledzonym (efekt ADHD: „ktoś mnie śledzi i nie ma tematów do rozmów"). Brak rampy dostosowanej do response rate usera.

→ #16 (Adaptive frequency ramp — rampa częstotliwości kontaktu)  → [✅ #13](https://github.com/Grandpa1001/hi-bibo/issues/13) 

### 6. Decay zachowań — zamrożony nastrój

Przed V1.3 jednorazowe zirytowanie usera = permanentna blokada inicjatywy bibo. Brak mechanizmu starzenia wpisów w zachowania_bieżące. Agent siedział na zamrożonych emocjach bez możliwości wyjścia z negatywnej pętli.

→ [✅ #13](https://github.com/Grandpa1001/hi-bibo/issues/13) 

### 7. Slot decision — za późno wprowadzony

Deterministyczny system slotów (MUST/MAY/SILENT) pojawił się dopiero w V1.3. Wcześniej agent sam decydował czy pisać — milczał 24h lub spamował. To powinien być fundament od V1.0.

→ [✅ #13](https://github.com/Grandpa1001/hi-bibo/issues/13) 

### 8. Wrażliwość na model LLM

Prompt nie jest odporny na zmianę modelu. Opus = za dużo filozofowania, długie odpowiedzi. Haiku = surface-level, brak refleksji, pisanie od czapy. Brak guardrails niezależnych od modelu (hard limit znaków, wymuszona struktura). Dobór modelu powinien być częścią specyfikacji, nie afterthought.

→ [#15 Model resilience — guardrails niezależne od modelu LLM](https://github.com/Grandpa1001/hi-bibo/issues/15) 

### 9. Brak metryki "czy to działa"

Brak mierzenia user satisfaction. analytics.py mierzy technikalia (breath count, slot distribution), nie czy user przeczytał/zignorował/odpowiedział na wiadomość.

→ [#2 Ewaluacja form komunikacji)](https://github.com/Grandpa1001/hi-bibo/issues/2) 
→ [#7 Rozbudowane statystyki partnera](https://github.com/Grandpa1001/hi-bibo/issues/7) 

### 10. Brak topic trackera w MAY_WRITE

Agent nie wie o czym pisał w ostatnich oddechach. Powtarza tematy, losowo pyta, brak ciągłości rozmowy. Potrzebny tracker „o czym pisałem w ostatnich 5 oddechach".

→ [#17 Topic tracker — śledzenie tematów ostatnich oddechów](https://github.com/Grandpa1001/hi-bibo/issues/17) 

---

### Werdykt

Bibo w wersji V1.3 jest **nieużywalny jako partner**. Core loop działa technicznie (cron budzi, decision daje slot, wiadomość leci), ale wartość dla usera jest zerowa lub negatywna.

**Konieczny Test Round 2** z fokusem na:
- Onboarding [#11](https://github.com/Grandpa1001/hi-bibo/issues/11) 
- Output sanitization [#14](https://github.com/Grandpa1001/hi-bibo/issues/14) 
- Model resilience [#15](https://github.com/Grandpa1001/hi-bibo/issues/15) 
- Adaptive frequency [#16](https://github.com/Grandpa1001/hi-bibo/issues/16) 
- Topic tracking [#17](https://github.com/Grandpa1001/hi-bibo/issues/17) 
- Migration script [#18](https://github.com/Grandpa1001/hi-bibo/issues/18) 
