Welcome to the finance-next-app wiki!


## Configurar a autentificação usando o Clerk

create application 
https://dashboard.clerk.com/apps/newv

marque as forma de autenticação
e copie e cole no .env a NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY e CLERK_SECRET_KEY gerada

## Adicionar Stripe
### Criar produto
catalogo de produto -> adicionar produto

### Adicionar no .env a NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY e STRIPE_SECRET_KEY (chave publicável e chave secreta)
![image](https://github.com/user-attachments/assets/cd840f4f-66fc-45b8-88a8-13fdf58c59bd)

### Adicionar no .env a STRIPE_PREMIUM_PLAN_PRICE_ID (copiar ID do preço)
![image](https://github.com/user-attachments/assets/d6c60059-b297-4da0-81ef-198dc34a9dec)

### Criar listener local
-> destino de evento -> adicionar ouvinte local

Seguir os passos a seguir no terminal

$ stripe login

$ stripe listen --forward-to localhost:3000/api/webhooks/stripe 
 
copiar a secret e colocar no .env STRIPE_WEBHOOK_SECRET=whsec_0dc5ea115df18e408d00c5d7f3cc1ce78f....

![image](https://github.com/user-attachments/assets/e3787b85-9a53-4815-b7a7-f526a144af3b)

### Adicionar no .env NEXT_PUBLIC_STRIPE_CUSTOMER_PORTAL_URL="https://billing.stripe.com/p/login/test_..."
Configurações -> Faturamento -> Portal do Cliente
![image](https://github.com/user-attachments/assets/75a7a2de-6214-46ab-be16-b9e682e43804)



### Adicionar OpenAI API Key no .env
open AI API -> settings -> API Keys -> Create new secret key 

OPENAI_API_KEY="sk-proj-nvj..."
