## Rozdział 1
- Testowanie jest formą kontroli jakości 
- Zapewnienie jakości to to podejście ukierunkowane na procesy i mające charakter prewencyjny, skupia się na wdrożeniu i udoskonalaniu procesów. 
- Zasady testowania: 
  1. Testowanie ujawnia defekty, a nie może dowieść ich braku. 
  2. Testowanie gruntowne jest niemożliwe.
  3. Wczesne testowanie oszczędza czas i pieniądze. 
  4. Defekty mogą się kumulować (zasada Pareto). 
  5. Testy ulegają zużyciu. 
  6. Testowanie zależy od kontekstu. 
  7. Przekonanie o braku defektów jest błędem.  
- Proces testowy z podziałem na grupy:
  - Analiza testów - "co należy przetestować"
  - Projektowanie testów - "jak należy testować" 
  - Implementacja testów (to także priorytetyzacja testów) 
  - Wykonanie testów 
  - Ukończenie testów 
- Czynniki brane podczas tworzenia testów **[Przydatne do stworzenia checklisty na pierwszą rozmowę z interesariuszami!!!]**
  - Interesariusze (potrzeby, oczekiwania, wymagania, gotowość do współpracy) 
  - Członkowie zespołu 
  - Dziedzina biznesowa (krytyczność przedmiotu testów, zdefiniowane ryzyka, potrzeby rynku, konkretne uregulowania prawne) 
  - Czynniki techniczne (architektura oprogramowania) 
  - Ograniczenia związane z projektem (zakres, terminy, budżet, zasoby) 
  - Czynniki organizacyjne (istniejące polityki, przyjęte praktyki) 
  - Cykl wytwarzania oprogramowania
  - Narzędzia (dostępność, łatwość użytkowania, zgodność) 
- *Rejestr ryzyk* zawiera wykaz ryzyk wraz z informacjami o prawdopodobieństwie, wpływie i sposobie łagodzenia każdego z nich. 

## Rozdział 2
- **SDLC** - Software Development Lifecycle - określa wzajemne relację między poszczególnymi fazami wytwarzania oprogramowania oraz czynności jakimi należy podjąć w ramach tego procesu. 
- **TDD** - Test-Driven Development | **ATDD** - Acceptance Test-Driven Development | **BDD** - Behavior-Driven Development \ 
  **Część wspólna:** Testy traktuje się jako czynnik określający sposób prowadzenia prac programistycznych.
- **FDD** - Feature-Driven Development 
- **XP** - eXtream Programming 
- **DDD** - Domain-Driven Development
- *Testowanie w projektach zwinnych* = dużo automatyzacji skupionej na testach regresji + testy manualne przy użyciu technik opartych na doświadczeniu. 
- **Shift Left Approach** - zasada wczesnego testowania
  - przeglądy specyfikacji z punktu widzenia testowania 
  - TDD
  - CI / CD
  - Analizy statyczne kodu 
  - Wykonywanie testowania niefunkcyjnego już od poziomu testów modułowych. 
- Poziomy testów: \
   I. Testowanie modułowe / jednostkowe / komponentowe \
   II. Testowanie integracji modułów \
   III. Testowanie systemów \
   IV. Testowanie integracyjne systemów \
   V. Testowanie akceptacyjne  
- Typy testów: 
  - Testowanie funkcjonalne - "co" powinien robić dany przedmiot testów
  - Testowanie niefunkcyjne - "jak" jak dobrze zachowuje się dany system 
  - Testowanie czarnoskrzynkowe - zewnętrzne 
  - Testowanie białoskrzynkowe - wewnętrznie
> Podział testowanie niefunkcyjnego zgodnie ze standardem ISO/IEC 25010: 
> - wydajność 
> - użyteczność 
> - niezawodność 
> - utrzymywalność 
> - kompatybilność 
> - zabezpieczenie 
> - przenaszalność    
- Retest vs. Testowanie regresji \
  *Retest* - sprawdzenie ponowne naprawionego buga \
  *Testowanie regresji* - pozwala sprawdzić, czy dana zmiana nie wprowadziła błędów do systemu/modułu. **(Zestaw testów regresji powinien się zwiększać po każdej iteracji lub kiedy powstaje nowa wersja produktu).** 

## Rozdział 3
Standard **ISO/IEC 20246** definiuje ogólny proces przeglądów formalnych - testowanie statyczane. 