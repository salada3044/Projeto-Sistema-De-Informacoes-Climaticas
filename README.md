# 🌦️ Sistema de Informações Climáticas em Tempo Real

## 📖 Sobre o Projeto

Este projeto consiste em uma aplicação Java desenvolvida para consultar dados meteorológicos em tempo real por meio de integração com a API da WeatherAPI.

O sistema recebe o nome de uma cidade digitado pelo usuário, realiza uma requisição HTTP utilizando `HttpClient` (Java 11+) e processa a resposta em formato JSON para exibir as informações meteorológicas no terminal.

<img src="img/Projeto Informações Climáticas.png"/>

---

## 🎯 Objetivos do Projeto

- Praticar consumo de API REST
- Trabalhar com requisições HTTP utilizando `HttpClient`
- Manipular dados em formato JSON
- Aplicar conceitos de Programação Orientada a Objetos
- Executar e compilar Java manualmente via terminal
- Separar informações sensíveis (API Key) do código-fonte

---

## ⚙️ Funcionamento

1. O usuário digita o nome da cidade.
2. O sistema codifica o nome da cidade para URL.
3. Uma requisição HTTP GET é enviada para a API.
4. A resposta em JSON é convertida em objeto `JSONObject`.
5. Os dados meteorológicos são extraídos e exibidos no terminal.

---

## 🌍 Informações Exibidas

- 📍 Cidade e país
- 🕒 Data e hora da última atualização
- 🌡️ Temperatura atual
- 🌡️ Sensação térmica
- ☁️ Condição do tempo
- 💧 Umidade
- 🌬️ Velocidade do vento
- 🌡️ Pressão atmosférica

---

## 🛠️ Tecnologias Utilizadas

- Java 11+
- `HttpClient`
- Biblioteca `org.json` (arquivo `.jar` presente na pasta do projeto)
- WeatherAPI
- Sublime Text
- Compilação manual via terminal

---

## 📁 Estrutura do Projeto
