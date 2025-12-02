# Template OpenAPI 3.0 – Documentação Base para APIs

Este repositório contém um **template OpenAPI 3.0.3** em formato YAML, projetado para ser reutilizado em qualquer projeto de desenvolvimento de APIs.  
O objetivo é garantir **clareza, consistência e padronização** na documentação.

---

## 📌 Conteúdo do Template

O arquivo `openapi-template.yaml` inclui:

### **1. Info**
Informações gerais da API:  
- Título  
- Descrição  
- Versão  
- Contato  

### **2. Servers**
Lista de ambientes (exemplo):  
- Desenvolvimento  
- Homologação  
- Produção  

### **3. Tags**
Organiza endpoints por área funcional.

### **4. Paths**
Modelo completo de CRUD para entidade “Usuário”.

### **5. Components**
Inclui:  
- Schemas reutilizáveis  
- Respostas padrão (400, 404, 500)  
- Parâmetros globais (page, limit, id)  
- Autenticação JWT (exemplo)

### **6. Security**
Exemplo configurado com Bearer JWT.

---

## 🚀 Como Usar o Template

### **1. Edite o arquivo `openapi-template.yaml`**
Substitua:
- Título da API  
- Descrição  
- URLs dos servidores  
- Nome da entidade (ex: usuários → produtos)

### **2. Ajuste os Schemas**
Crie ou edite modelos em `components > schemas`.

### **3. Adicione novos endpoints**
Duplique blocos dentro de `paths` conforme necessário.

### **4. Valide sua documentação**
Use ferramentas como:
- Swagger Editor  
- Swagger UI  
- Postman  
- Insomnia  

---

## 📚 Exemplo de Personalização

Para criar documentação de “Produtos”, substitua:

```
/usuarios → /produtos
```

E altere os schemas:

```
Usuario → Produto
UsuarioCreate → ProdutoCreate
UsuarioUpdate → ProdutoUpdate
```

---

## 🎯 Objetivo

Oferecer uma base sólida para criar documentação OpenAPI completa, padronizada e reutilizável.

