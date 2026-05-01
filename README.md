# 🚀 Landing Page - Desafio 01 (Trilha CSS DIO)


---

## 📌 Sobre o projeto

Este projeto foi desenvolvido como parte do **Desafio 01 da Trilha de CSS da DIO**.
A proposta original era construir uma Landing Page a partir de um layout do Figma, aplicando os fundamentos de HTML e CSS.

👉 **Diferencial desta versão:** além de concluir o desafio, implementei uma estrutura baseada em **Design System**, aproximando o projeto de um padrão profissional utilizado no mercado.

---

## 🌐 Demo

🔗 **Acesse o projeto online:**
👉 https://github.com/ThiegoSilva/trilha-css-desafio-01

---

## 🎨 Layout de referência

O layout foi baseado no protótipo oficial do desafio:

👉 https://www.figma.com/file/3PiokoJj9IhGDnNiWAJbz7/DIO---Desafio-01

---

## 🧠 Conceitos aplicados

### ✅ Fundamentos

* Estruturação semântica com HTML5
* Estilização com CSS3
* Uso de unidades relativas e absolutas
* Trabalhando com imagens e background

---

### 🚀 Avançado (além do desafio)

#### 🔹 Design System com CSS Variables

Criação de tokens globais para padronização:

```css
:root {
  --color-primary: #33A8DB;
  --color-text: #ffffff;
  --space-md: 24px;
  --radius-button: 30px;
}
```

---

#### 🔹 Padronização de estilos

Uso consistente de variáveis:

```css
color: var(--color-primary);
margin-bottom: var(--space-md);
```

---

#### 🔹 Gradientes reutilizáveis

```css
--gradient-primary: linear-gradient(
  var(--color-primary),
  var(--color-primary-dark)
);
```

---

#### 🔹 Código escalável

Estrutura preparada para:

* manutenção facilitada
* reutilização de estilos
* implementação futura de temas (dark/light)

---

## 🧩 Estrutura do projeto

```bash
📁 projeto/
├── 📁 assets/
│   └── images/
│   └── css/
│       ├── 📄 global.css
│       ├── 📄 reset.css
│       └── 📄 styles.css
├── 📄 index.html
├── 📄 styles.css
└── 📄 README.md
```

---

## 🛠️ Tecnologias utilizadas

* HTML5
* CSS3
* Flexbox
* CSS Custom Properties (variáveis)

---

## 🎯 Funcionalidades

* Layout fiel ao Figma
* Texto com efeito gradiente
* Componentes reutilizáveis
* Estilização consistente
* Estrutura pronta para evolução

---

## ⚠️ Observações técnicas

Para garantir compatibilidade do gradiente no texto:

```css
background-clip: text;
-webkit-background-clip: text;
color: transparent;
```

---

## 📈 Melhorias futuras

* 📱 Responsividade (mobile-first)
* 🌙 Dark mode com troca de variáveis
* 🧱 Separação do CSS (tokens, components, layout)
* ⚡ Otimização de performance

---

## 💻 Como executar

```bash
git clone https://github.com/ThiegoSilva/trilha-css-desafio-01
cd SEU-REPOSITORIO
```

Depois, abra o arquivo `index.html` no navegador.

---

## 👨‍💻 Autor

Desenvolvido por **Thiego Silva**

🔗 https://github.com/SEU-USUARIO

---

## 🏁 Conclusão

Este projeto começou como um exercício básico, mas evoluiu para uma implementação mais estruturada, aplicando conceitos reais de organização de CSS e Design System.

Isso torna o código mais limpo, reutilizável e preparado para projetos maiores 🚀
