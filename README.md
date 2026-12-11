<p align="center">
  <img src="assets/cover.png" width="100%" alt="Mapa com imóveis em leilão filtrados" />
</p>

<h1 align="center">AnaliseImoveis</h1>

<p align="center">Plataforma de inteligência para <b>imóveis em leilão</b>: busca, higieniza e analisa os imóveis da Caixa Econômica Federal e mostra as oportunidades em um mapa interativo, com o deságio de cada uma.</p>

<p align="center">
  <img src="https://img.shields.io/badge/Next.js-App_Router-000000?logo=nextdotjs" />
  <img src="https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black" />
  <img src="https://img.shields.io/badge/TypeScript-strict-3178C6?logo=typescript&logoColor=white" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white" />
  <img src="https://img.shields.io/badge/Mapbox_/_MapLibre-GL-4264FB?logo=mapbox" />
</p>

> 🔒 O código-fonte é privado. Este repositório apresenta o projeto: o que ele faz, como foi construído e as decisões técnicas por trás dele.

---

## 💡 Sobre o projeto

A Caixa publica milhares de imóveis à venda em leilão, mas em listas CSV difíceis de analisar. O **AnaliseImoveis** transforma essa lista em uma experiência visual: a pessoa escolhe a cidade, o tipo de imóvel, o orçamento e o desconto mínimo, e vê na hora as melhores oportunidades no mapa.

## ✨ Funcionalidades

- 🔎 **Busca com filtros**: estado e cidade, tipo de imóvel (apartamento, casa, terreno, comercial), orçamento máximo e deságio mínimo
- 🗺️ **Explorador em tela dividida**: lista lateral sincronizada com um mapa escuro interativo; clicar em um imóvel leva a câmera até ele (`flyTo`)
- 📍 **Pins personalizados** com a foto do imóvel e o percentual de desconto
- 💰 **Análise financeira**: preço mínimo, valor de avaliação e deságio calculado para cada imóvel; ordenação por maior desconto ou menor preço
- 🏠 **Detalhes do imóvel**: quartos, vagas, banheiros, área, modalidade de venda e link direto para a página da Caixa
- 🖼️ **Imagens em 3 camadas**: foto oficial da Caixa → vista de satélite do endereço → ilustração de fallback
- 📤 **Importação do CSV oficial** da Caixa (`Lista_imoveis_{UF}.csv`), como alternativa quando o site bloqueia o acesso automatizado
- 🧭 **Geocodificação** de endereços com cache, e fallback determinístico pelo centro da cidade para os pins nunca se sobreporem

## 🛠️ Stack

| Camada | Tecnologias |
| --- | --- |
| Front-end | Next.js (App Router), React, TypeScript strict, Tailwind CSS, Lucide |
| Mapa | Mapbox GL JS, com fallback automático para MapLibre GL |
| Back-end | Route Handlers do Next.js, parser de CSV próprio (ISO-8859-1/UTF-8) |
| Validação | Zod |
| Testes | Node Test Runner (testes de domínio) |

## 🏛️ Arquitetura

O projeto segue **Clean Architecture**, com o domínio isolado de frameworks:

```
src/
├── core/
│   ├── domain/          # Entidades (AuctionProperty), Value Objects, Result<T, DomainError>, portas
│   └── application/     # Casos de uso (SearchCaixaAuctionsByCity) e DTOs
├── infrastructure/
│   ├── providers/caixa/ # Adapter da Caixa + parser do CSV oficial
│   ├── geocoding/       # Adapter Mapbox + centroides das cidades brasileiras
│   ├── cache/           # Cache em memória por UF
│   └── security/        # Rate limiting e sanitização de entrada
└── presentation/        # Componentes React (Home e Map Explorer)
```

### 🛡️ Segurança

- Proteção **anti-SSRF** no acesso às fontes externas
- **Rate limiting** por IP nas rotas de API
- Validação e sanitização estrita das entradas com **Zod**
- Headers HTTP de segurança: CSP, `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`
- Base de contingência contra bloqueios de WAF/Captcha

### 📋 Spec-Driven Development

Desenvolvido com o **GitHub Spec Kit**: constituição do projeto, especificação, plano técnico e tarefas escritos antes da implementação.

## 🗺️ Próximos passos

- Outros bancos leiloeiros (Itaú, Santander, Bradesco)
- Comparativo com preços de mercado da região

---

<p align="center">Desenvolvido por <a href="https://github.com/br-gabriel">Gabriel</a></p>
