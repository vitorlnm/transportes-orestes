<div align="center">

<img src="icons/icon-192.png" width="96" alt="Ícone do app Frete mínimo">

# Frete mínimo · Transportes Orestes

**O frete vale a pena? A resposta em 3 toques.**<br>
Piso da ANTT, custo real do caminhão, proposta com a marca da empresa e o teto do MEI, num app que cabe no bolso.

[![Abrir o app](https://img.shields.io/badge/Abrir_o_app-f6b80f?style=for-the-badge&logo=googlechrome&logoColor=1a1400)](https://vitorlnm.github.io/transportes-orestes/)
&nbsp;
![PWA](https://img.shields.io/badge/PWA-instalável-22344d?style=for-the-badge&logo=pwa&logoColor=white)
&nbsp;
![Offline](https://img.shields.io/badge/funciona-sem_internet-22344d?style=for-the-badge)

</div>

<br>

<table align="center">
  <tr>
    <td align="center"><img src="docs/tela-inicio.png" width="260" alt="Tela inicial com a foto do caminhão, o campo de faturamento do MEI, o botão Calcular um frete e as outras opções"></td>
    <td align="center"><img src="docs/tela-frete.png" width="260" alt="Resultado do frete: bom frete, R$ 2.600,00 divididos em 2 CT-es de R$ 1.300,00"></td>
    <td align="center"><img src="docs/tela-mei.png" width="260" alt="Teto do MEI mostrando quanto ainda cabe no ano"></td>
  </tr>
  <tr>
    <td align="center"><sub><b>Início</b> · o faturamento e tudo a um toque</sub></td>
    <td align="center"><sub><b>Esse frete vale?</b> · a resposta e o valor por CT-e</sub></td>
    <td align="center"><sub><b>Teto do MEI</b> · quanto ainda cabe</sub></td>
  </tr>
</table>

<p align="center"><sub>Capturas com valores de exemplo.</sub></p>

---

## ✦ O que o app faz

| | |
|---|---|
| 🛣️ **Esse frete vale?** | Três perguntas, uma por tela: km, caminhão e valor oferecido. Um ponto vermelho, amarelo ou verde dá a resposta, com o valor de cada CT-e em destaque e a mensagem pronta para mandar ao cliente pelo WhatsApp. |
| 📄 **Proposta com a marca** | Cliente, cidades e valor. Sai uma proposta em azul-marinho e dourado (as cores da empresa), com a foto do caminhão, para baixar como imagem ou enviar como texto. |
| ⛽ **Teto do MEI** | Você digita quanto já faturou no ano, direto na tela inicial, e o app mostra quanto ainda cabe, com alertas em 85%, 100% e 120% do limite. |
| 🧮 **E se eu virar ME?** | Compara, com números, o imposto do ano como MEI e como ME no Simples Nacional, e calcula quanto subir no frete para ganhar o mesmo. |
| ⚙️ **Meu caminhão** | Diesel, consumo, manutenção e lucro desejado. Preencha uma vez e o app avisa quando um frete não paga os seus gastos. |

## ✦ Instale no celular

O app é um **PWA**: não precisa de loja e ocupa quase nada.

1. Abra **[vitorlnm.github.io/transportes-orestes](https://vitorlnm.github.io/transportes-orestes/)** no celular.
2. **Android (Chrome):** menu **⋮** → **Instalar app**.<br>
   **iPhone (Safari):** botão **Compartilhar** → **Adicionar à Tela de Início**.
3. Pronto. O ícone aparece na tela inicial e o app abre **mesmo sem sinal**.

## ✦ As regras por trás das contas

**Piso mínimo da ANTT** (Tabela A, lotação, carga geral):

```
piso = km × CCD + CC        (o pedágio é cobrado à parte e não entra no piso)
```

| Eixos | CCD (R$/km) | CC (R$) |
|:---:|---:|---:|
| 2 | 4,0738 | 451,84 |
| 3 | 5,2177 | 541,86 |
| 4 | 5,9180 | 588,86 |
| 5 | 6,8284 | 657,56 |
| 6 | 7,5347 | 671,93 |
| 7 | 8,2727 | 831,66 |
| 9 | 9,4114 | 903,32 |

<sub>CCD: Portaria SUROC nº 22/2026, em vigor desde 30/09/2026. CC: Resolução ANTT nº 6.084/2026. Os valores podem ser ajustados no próprio app quando a ANTT publicar um reajuste.</sub>

**MEI caminhoneiro:** limite de **R$ 251.600,00 por ano** (LC 188/2021).

- Até 20% acima: DAS complementar sobre o excesso e passa a ME no ano seguinte.
- Mais de 20% acima: o desenquadramento retroage a janeiro.

> [!IMPORTANT]
> **A ANTT fixa só o mínimo: não existe valor máximo de frete.**<br>
> Nos CT-es, no CIOT e no MDF-e vai sempre o valor realmente recebido, seja em Pix, dinheiro ou boleto. O app nunca sugere outra coisa.

## ✦ Privacidade

Tudo o que você digita fica **só no seu aparelho** (`localStorage`). Não há conta, servidor nem rastreamento.

## ✦ Por dentro

```
index.html             o app inteiro: HTML, CSS e JavaScript, sem framework
sw.js                  service worker: cache para uso offline
manifest.webmanifest   nome, cores e ícones para a instalação
icons/                 ícones do app
caminhao.jpg           foto usada na capa e na proposta
docs/                  capturas deste README
```

- **Sem build:** é só servir a pasta. Para testar no computador, rode `python -m http.server` e abra `http://localhost:8000`.
- **Atualização:** a cada mudança, aumente `VERSAO` em `sw.js` para os celulares baixarem a versão nova.
- **Publicação:** GitHub Pages, a partir da branch `main`.

---

<div align="center">
<sub>
<b>TRANSPORTES ORESTES</b> · Transporte rodoviário de cargas · Portão/RS<br>
As contas de imposto são estimativas: confirme sempre com o seu contador.
</sub>
</div>
