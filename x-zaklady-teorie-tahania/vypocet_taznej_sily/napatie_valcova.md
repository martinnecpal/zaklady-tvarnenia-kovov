---
lang: sk-SK
kapitola: 10.3.2
---

### Napätie a sily vo valcovej časti prievlaku

Vytkneme vo valcovej časti prievlaku element objemu o hrúbke $$dx$$ (obr. 273). Na tento elementárny objem pôsobí normálové napätie $$\sigma_n$$ a pozdĺžne napätie $$\sigma_1$$ a $$(\sigma_1+d\sigma_1)$$. Rovnica rovnováhy napätia má potom nasledovný tvar:

<figure><img src="../../.gitbook/assets/nap_vo_valcovej_casti.png" alt=""><figcaption></figcaption></figure>
<p align="center">Obr. 273. Napätie vo valcovej časti prievlaku</p>

$$
\begin{aligned}
    &d\sigma_1 \cdot \frac{\pi \cdot d_1^2}{4}+\mu \cdot \sigma_n \cdot \pi \cdot d_1 \cdot dx=0\\
    &d_1 \cdot d\sigma_1+4\mu \cdot \sigma_n \cdot dx=0
\end{aligned}
\tag{10.23}
$$

Pre normálové napätie $$\sigma_n$$ vo valcovej časti prievlaku je možné písať pri dodržaní podmienky plastičnosti tento výraz: $$\sigma_n=\sigma_K-\sigma_1$$. Ak tento výraz dosadíme do rovnice (10.23), dostaneme vzťah tvaru: $$d_1 \cdot d\sigma_1+4\mu \cdot (\sigma_K-\sigma_1) \cdot dx=0$$. Po úprave a integrovaní vychádza:

$$
\begin{aligned}
    &4\mu \cdot x=d_1 \cdot \ln\left[C(\sigma_K-\sigma_1)\right]\\
    &x=\ln\left[C(\sigma_K-\sigma_1)\right]^{\frac{d_1}{4\mu}}\\
    &e^x=\left[C \cdot (\sigma_K-\sigma_1)\right]^{\frac{d_1}{4\mu}}
\end{aligned}
\tag{10.24}
$$

Veľkosť integračnej konštanty $$C$$ je možné určiť z okrajovej podmienky: pri $$x=l_K$$, t. j. na začiatku kalibračnej časti, je pozdĺžne napätie rovné napätiu $$\sigma_1$$ na konci kužeľovej časti:

$$
C=\frac{e^{\frac{4\mu \cdot l_K}{d_1}}}{\sigma_K-\sigma_1}
$$

Pri $$x=0$$ je pozdĺžne napätie $$\sigma_1^{\prime}$$. Je to pozdĺžne napätie na konci kalibračnej valcovitej časti prievlaku, zväčšené oproti napätiu na začiatku tejto časti o odpor vonkajšieho trenia:

$$
\sigma_1^{\prime}=\sigma_K-e^{-\frac{4\mu \cdot l_K}{d_1}} \cdot (\sigma_K-\sigma_1)
$$

Z tohoto vychádza pre pozdĺžne napätie v kalibračnej časti pripadajúce len na prekonanie trenia takáto rovnica:

$$
\begin{aligned}
    \sigma_{1K}&=\sigma_1^{\prime}-\sigma_1=\\
    &=\sigma_K-(\sigma_K-\sigma_1) \cdot e^{-\frac{4\mu \cdot l_K}{d_1}}-\sigma_1=(\sigma_K-\sigma_1)\left(1-e^{-\frac{4\mu \cdot l_K}{d_1}}\right)
\end{aligned}
\tag{10.25}
$$

Z tejto rovnice je zrejmé, že pozdĺžne napätie $$\sigma_{1K}$$ v kalibračnej časti prievlaku vzrastá s jeho dĺžkou $$l_K$$ a s klesajúcou hodnotou napätia $$\sigma_1$$ na konci kužeľovej časti prievlaku.