# 🌍 Around the World - Lazy Load com JavaScript

Projeto desenvolvido com **HTML, CSS e JavaScript** para demonstrar a técnica de **Lazy Load de imagens** utilizando a API **Intersection Observer**.  
As imagens são carregadas inicialmente em baixa resolução e, conforme o usuário rola a página, são substituídas automaticamente por versões em alta qualidade quando entram na área visível da tela.

## 🚀 Demonstração

<img width="1349" height="647" alt="image" src="https://github.com/user-attachments/assets/4c5be1ea-4d52-44ff-9f67-e8e1ebc81204" />
<img width="1347" height="647" alt="2" src="https://github.com/user-attachments/assets/ddc370ca-f5a4-412d-8f22-13ee9a2231ca" />

## 📸 Funcionalidades

- ✅ Lazy Load de imagens
- ✅ Uso da API `IntersectionObserver`
- ✅ Imagens carregadas inicialmente em baixa resolução
- ✅ Substituição automática por imagens em alta qualidade ao aparecerem na tela
- ✅ Melhor performance no carregamento inicial da página

## 🛠️ Tecnologias Utilizadas

- HTML5
- CSS3
- JavaScript (ES6)

## 📚 Conceitos Aplicados

### 🔹 Intersection Observer
A API monitora quando um elemento entra ou sai da área visível do navegador (`viewport`), permitindo carregar recursos apenas quando necessário.

### 🔹 Otimização de Performance
As imagens começam com largura reduzida (`w=10`) para carregar rapidamente.  
Quando visíveis, o JavaScript altera a URL para carregar a versão maior (`w=1000`).

## 📂 Estrutura do Projeto

```bash
📁 projeto-lazy-load
 ┣ 📁 src
 ┃ ┣ 📁 css
 ┃ ┃ ┗ 📄 style.css
 ┃ ┗ 📁 javascript
 ┃   ┗ 📄 scripts.js
 ┣ 📄 index.html
 ┗ 📄 README.md
