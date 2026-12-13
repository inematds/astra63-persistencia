# Vale esperar 13 horas? · O modo persistente do GPT-6.3 Astra

[![Vale esperar 13 horas? Mais tempo deu mais acerto. Cabe no seu prazo?](guia/assets/banner.jpg)](https://inematds.github.io/astra63-persistencia/guia/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## O que é

Uma calculadora de prazo para quem tem hora de entregar e quer saber se vale deixar a IA trabalhando mais tempo. O GPT-6.3 Astra, a IA da OpenAI, ganhou um modo persistente, que insiste por horas no mesmo problema. Num teste de matemática ele acertou mais, 78,5% contra 67,3%, mas a média relatada foi de 13 horas contra 44 minutos. Você digita as horas que tem e vê qual modo cabe. O material traz também um pedido pronto para decidir com a sua IA. Para usar, basta um navegador.

## 📖 Guia de uso

Guia completo: **https://inematds.github.io/astra63-persistencia/guia/**

Abrir a calculadora no navegador: https://inematds.github.io/astra63-persistencia/kit/

<!-- VIDEO: astra63-persistencia -->

## Comece colando este pedido na sua IA

```text
Quero decidir se vale deixar uma IA trabalhando por horas numa tarefa minha ou usar o modo mais curto. Não comece a tarefa: primeiro me ajude a decidir.

Dados publicados sobre o GPT-6.3 Astra, só como referência:
- Pesquisa matemática: 67,3% de acerto no modo máximo (média relatada de 44 minutos) e 78,5% no persistente (780 minutos).
- KernelGen 1P, programação muito especializada: 60,8% no máximo (39 minutos) e 76,5% no persistente (1164 minutos).
As taxas são da OpenAI. Os tempos são médias relatadas, sem garantia.

1. Pergunte qual é a tarefa, a hora da entrega e quanto tempo eu preciso para conferir. Espere a minha resposta.
2. Tire o tempo de conferir do prazo e diga qual média cabe no que sobrou. Mostre a conta.
3. Diga se a minha tarefa se parece com esses testes. Se não parecer, avise que os números não valem para ela.
4. Monte um teste: a mesma tarefa no modo curto, repetida se couber, e no modo longo. Diga o que conta como resposta boa.
5. Faça uma ficha para eu preencher: hora de início, hora da primeira resposta que serviu, minutos de correção e erros que sobraram.
6. Marque a hora em que devo parar de esperar e entregar o que já tenho.
Escreva em linguagem simples.
```

## Limites

- As taxas de acerto são da OpenAI, em avaliações internas com problemas difíceis.
- Os tempos são médias relatadas em análise do lançamento. Não são do texto do anúncio, e o INEMA não os mediu.
- Média não garante hora de entrega.
- Não medimos custo nem consumo da assinatura.

---

## Instalação técnica

Pré-requisitos: um navegador e, para rodar localmente, `git` e Python 3. Não usa chave de API.

```sh
git clone https://github.com/inematds/astra63-persistencia.git
cd astra63-persistencia
python3 -m http.server 8091 --bind 127.0.0.1
```

Abra http://127.0.0.1:8091/kit/

| Arquivo | O que é |
|---|---|
| `kit/index.html` | a calculadora: teste, prazo, taxa de acerto e tempo médio |
| `guia/` | esta explicação em três idiomas |

Teste: escolha o teste, digite o prazo e compare.

| Teste | Prazo | Esperado |
|---|---|---|
| Pesquisa matemática | 8 h | só o máximo cabe |
| Pesquisa matemática | 14 h | os dois cabem |
| Programação muito especializada (KernelGen 1P) | 14 h | só o máximo cabe |

## O processo, do início ao fim

1. 🧠 Anotar as taxas publicadas e os tempos médios relatados · `kit/index.html`
2. ⚙️ Comparar o prazo digitado com cada média · mesma página
3. 🤖 Decidir com a sua IA e montar o teste · pedido acima
4. 🤖 Rodar primeiro o modo curto, depois o longo
5. 🧠 Anotar a hora da primeira resposta que serviu e entregar no prazo

Construir do zero: [PLAYBOOK](PLAYBOOK.md) · Fonte das taxas: [anúncio da OpenAI](https://openai.com/index/introducing-gpt-6-3-astra/)
