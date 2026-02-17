# Movie Recommendation System

Ten projekt to zaawansowany system rekomendacji filmowych zrealizowany w środowisku Python.
Implementuje on kilka różnych podejść do filtrowania danych, od prostych modeli sąsiedztwa po hybrydowe systemy ważące treść i popularność filmów.

## Kluczowe Funkcjonalności

### 1. Collaborative Filtering (k-NN)
* Wykorzystanie algorytmu **k-Nearest Neighbors** z metryką podobieństwa cosinusowego do znajdowania filmów ocenianych w podobny sposób przez użytkowników.
* Transformacja danych do postaci macierzy rzadkiej (**CSR Matrix**) w celu optymalizacji wydajności obliczeniowej.

### 2. Content-Based Filtering (TF-IDF)
* Budowa profili filmów na podstawie ich gatunków oraz tagów nadawanych przez użytkowników.
* Zastosowanie **TfidfVectorizer** do przekształcenia metadanych tekstowych na wektory liczbowe.
* Inteligentne **czyszczenie danych**: usunięcie powtarzających się fraz (np. "Leonardo DiCaprio"), aby uniknąć błędnego faworyzowania filmów na podstawie jednego aktora zamiast tematyki.

### 3. System Hybrydowy i Personalizacja
* **Hybrid Score**: Algorytm łączący podobieństwo treści z popularnością filmu (liczbą głosów) przy użyciu parametru `alpha`.
* **User Profiling**: Funkcja generująca rekomendacje dla konkretnego użytkownika na podstawie jego średniego profilu gustu z uwzględnieniem tylko wysoko ocenionych filmów.
* **Filtrowanie czasowe**: Możliwość zawężenia wyników do filmów wydanych po konkretnym roku.

## Stack Technologiczny

* **Język**: Python.
* **Biblioteki**: 
  * `pandas`, `numpy` (przetwarzanie danych).
  * `scikit-learn` (TF-IDF, podobieństwo cosinusowe, k-NN).
  * `scipy` (macierze rzadkie).
* **Zbiór danych**: MovieLens (Small Dataset).
