=============================
Kompletny przykład pliku RST
=============================

.. contents:: Spis treści
   :depth: 2
   :local:

Wprowadzenie
============

To jest przykładowy plik reStructuredText prezentujący większość funkcji
formatowania. Zawiera nagłówki, akapity, listy, tabele, przypisy i więcej.
Możesz użyć *kursywy*, **pogrubienia**, ``dosłownego kodu`` oraz
:subscript:`indeks dolny` i :superscript:`indeks górny`.

Odniesienia i linki
===================

Linki nazwane można tworzyć tak jak w docelowych dokumentach Sphinx.
Zobacz `dokumentację reStructuredText`_ aby dowiedzieć się więcej.
Można także używać linków anonimowych do `Google <https://www.google.com>`_.

.. _dokumentację reStructuredText: https://docutils.sourceforge.io/rst.html

Możliwe jest również odwoływanie się do przypisów [#]_ i cytatów [ref]_.

Listy i wypunktowania
======================

Listy wypunktowane:

* Pierwszy element
* Drugi element z podlistą:

  - Podpunkt A
  - Podpunkt B

Listy numerowane:

1. Pierwszy krok
2. Drugi krok
3. Trzeci krok

Listy definicji:

Terminus
  Wyjaśnienie pojęcia.

Listy pól:

:Autor:   Jan Kowalski
:Wersja:  1.0
:Status:  Wersja demonstracyjna

Listy opcji (przydatne w dokumentacji CLI):

.. option:: -v, --verbose

   Włącza szczegółowe logowanie.

Adnotacje i ostrzeżenia
=======================

.. note::

   To jest przykładowa notatka.

.. warning::

   To jest ostrzeżenie.

.. tip::

   To jest wskazówka.

Cytaty blokowe
==============

  "Dokumentacja jest jak ogród; wymaga stałej pielęgnacji." -- Ktoś mądry

Kod i bloki literalne
======================

Kod wbudowany: ``print("Hello, world!")``

Blok literalny::

   To jest tekst zachowujący oryginalne formatowanie.
   Możesz używać go do prezentowania plików konfiguracyjnych.

Przykład kodu z wyróżnianiem składni:

.. code-block:: python

   def greet(name: str) -> str:
       """Zwraca powitanie."""
       return f"Witaj, {name}!"

   if __name__ == "__main__":
       print(greet("Czytelniku"))

Tabele
======

Tabela siatkowa:

+---------------+------------------------+
| Kolumna 1     | Kolumna 2              |
+===============+========================+
| Wiersz 1      | Przykładowa zawartość  |
+---------------+------------------------+
| Wiersz 2      | Kolejna komórka        |
+---------------+------------------------+

Tabela prosta:

=====  =====  ======
Kol1   Kol2   Opis
=====  =====  ======
A      B      Pierwszy wiersz
C      D      Drugi wiersz
=====  =====  ======

Obrazy i multimedia
===================

.. image:: https://via.placeholder.com/300x150.png
   :alt: Obraz przykładowy
   :align: center
   :scale: 80

Matematyka
==========

Możesz osadzić wzory matematyczne:

.. math::

   e^{i\pi} + 1 = 0

Komentarze i wstawki surowe
===========================

.. This is a comment that will not appear in the rendered output.

.. raw:: html

   <div class="custom-html">Ten blok zostanie wyrenderowany jako HTML.</div>

Substitutions i inline literal blocks
=====================================

.. |logo| image:: https://via.placeholder.com/64.png
   :height: 32px

To jest użycie substytucji |logo| w tekście.

Możesz także użyć cytatu o nazwie "literal inline"::

   ``To jest przykład literal inline``

Przypisy i bibliografia
=======================

[#]  To jest przypis dolny.

.. [ref] Autor, *Tytuł dzieła*, 2024.

Indeks i słownik
================

.. glossary::

   reStructuredText
     Język znaczników używany do dokumentacji.

   Sphinx
     Generator dokumentacji, który przetwarza pliki RST.

ToDo i komentarze do reviewerów
===============================

.. todo::

   Uzupełnij dodatkowe przykłady, jeśli to konieczne.

.. admonition:: Dla recenzenta
   :class: reviewer-note

   Sprawdź, czy wszystkie sekcje zostały ujęte.

