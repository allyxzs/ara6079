# Guia de Trabalho e Renda na Cidade · ARA 6079

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara6079/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara6079/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Guia de Trabalho e Renda na Cidade logo">

**Guia de cursos gratuitos de qualificação.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Guia de cursos gratuitos de qualificação. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Compare por certificado, horário e trajeto — curso gratuito que você não alcança três noites por semana não é gratuito.
- Confira quem emite o certificado e se os empregadores da sua área o reconhecem antes de se inscrever.
- Progresso é informação, não pressão: uma semana mais lenta é dado para o plano, e a vida real dita o ritmo antes de qualquer prazo.
- Tudo fica neste aparelho: exporte um backup JSON local sob seu controle; nada sobre você é enviado a lugar nenhum.

![Screenshot](assets/print.png)

## Como rodar

Você precisa de [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:60790> — EN por padrão, PT/ES no seletor (preferência salva).

## Exemplo real (demo determinística)

Entradas (veja `exemplo/entrada.json`):

- **Cursos gratuitos a comparar no guia** = `45.0`
- **Já comparados** = `15.0`
- **Cursos comparados por semana** = `3.0`
- **Semanas de comparação** = `7.0`

Saídas:

- **Falta comparar**: `30.0`
- **Necessário por semana**: `4.29`
- **Projeção de comparados**: `36.0`
- **Progresso até aqui (%)**: `33.33`

```console
$ ./bin/ara6079 demo
Guia de Trabalho e Renda na Cidade
{"agent": "ara6079", "name": "City Work & Income Guide", "inputs": [45.0, 15.0, 3.0, 7.0], "result": [30.0, 4.29, 36.0, 33.33]}
$ ./bin/ara6079 calculate 45.0 15.0 3.0 7.0 1
```

![Número principal por variante](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara6079","port":60790}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib ligado só em `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e em `POST /api/calculate`, e os specs prendem os três aos mesmos números. Rota desconhecida responde JSON 404, método errado em rota conhecida JSON 405, entrada inválida JSON 400.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Seus dados nunca saem desta máquina; exportar e importar são arquivos JSON locais sob seu controle.

## Limites honestos

Ferramenta educativa e local: sem contas, sem rastreamento, e nenhum dado de renda ou de busca de trabalho sai deste aparelho. Não garante emprego nem renda e não é recomendação financeira personalizada; os números são suas próprias estimativas. Confira quem emite o certificado e se os empregadores da sua área o reconhecem antes de se inscrever.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo com caso conferido à mão, fator de variante, validação, limites educativos nos três idiomas, export/import local, página trilíngue, exemplo de acessibilidade - link de pular, foco visível, aria-live, movimento reduzido, texto alternativo - READMEs linkados, gráfico determinístico), a demo, diff do gráfico e build limpo.

## Licença

MIT © 2026 allyxzs. Parte da família ARA (60xx · Bairro, Cidade & Vida Urbana).
