# Základy tvárnenia kovov

Zdrojové súbory knihy v systéme [Quarto](https://quarto.org).

Kniha na webe: <https://martinnecpal.github.io/zaklady-tvarnenia-kovov/>. Po každej zmene v hlavnej vetve sa obnoví automaticky (`.github/workflows/publikovanie.yml`).

## Zostavenie knihy

1. Nainštalujte [Quarto](https://quarto.org/docs/get-started/). Na PDF je potrebný aj LaTeX: `quarto install tinytex`.
2. Živý náhľad pri písaní: `quarto preview`
3. Celá kniha (web aj PDF) do priečinka `_book`: `quarto render`

## Štruktúra

| Súbor | Obsah |
|---|---|
| `_quarto.yml` | nastavenia knihy a poradie kapitol |
| `index.qmd` | úvodná stránka |
| `kapitoly/` | jeden súbor na kapitolu, 01 až 10 |
| `obrazky/` | všetky obrázky |

## Ako písať

Čísla rovníc a obrázkov sa píšu ručne podľa predlohy, čísla sekcií dopĺňa Quarto.

Rovnica s číslom a odkaz na ňu:

```markdown
::: {#rov-2-21}
$$
S_\sigma = \frac{3}{\sqrt{2}} \cdot \tau_8
\tag{2.21}
$$
:::

Podľa rovnice [(2.21)](#rov-2-21) ...
```

Obrázok a odkaz naň:

```markdown
::: {#obr-12}
![Obr. 12. Popis obrázka](../obrazky/obr12.png)
:::

Na [obr. 12](#obr-12) ...
```

Tabuľka a odkaz na ňu:

```markdown
::: {#tab-7}
| Kov | Teplota [°C] |
|:---|:---:|
| Olovo | 327 |

: Tabuľka 7. Popis tabuľky
:::

V [tabuľke 7](#tab-7) ...
```

Odkaz na sekciu: `[kap. 2.3.3](#sec-2-3-3)`.

Obrázok `deformacny_odpor` je vektorový: web používa verziu `.svg`, PDF verziu `.pdf`. Pri úprave treba zmeniť obe.
