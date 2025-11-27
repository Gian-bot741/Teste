# Teste
Testes e Desafios 

1.	Arquitetura Adotada
Atendendo aos requisitos pedidos, usarei dois padrões de projeto principais:

•	Estratégia (Strategy Pattern): Define uma família de algoritmos que vai encapsular cada um deles e os tornar intercambiáveis. Isso permite que o sistema troque de FastPay para SecurePay sem alterar o código do controlador ou da rota.

•	Adaptador (Adapter Pattern): Como cada API externa tem um payload diferente (transaction_amount vs amount_cents), vou criar adaptadores que convertem a entrada padrão do sistema para o formato específico de cada provedor.

Fluxo:
1.	API: Recebe o pedido padrão (/payments).
2.	Service: Decide qual estratégia usar (lógica de < R$100).
3.	Strategy/Adapter: Converte os dados, calcula taxas específicas e chama o provedor externo (simulado).
4.	Fallback: Se a estratégia principal falhar, o service captura o erro e tenta a secundária.

2.	Implementação do Código
Usarei o Node.js com o TypeScript devido à sua forte tipagem, essencial em interfaces de pagamento, e de fácil uso com I/O assíncrono.

Estrutura do Projeto
Plaintext
/src
  /interfaces
    PaymentStrategy.ts
  /providers
    FastPayProvider.ts
    SecurePayProvider.ts
  /services
    PaymentService.ts
  app.ts
Dockerfile
docker-compose.yml

Interface Comum (src/interfaces/PaymentStrategy.ts)
Define o contrato que todo provedor deverá seguir.
TypeScript
export interface PaymentResult {
  id: string | number;
  externalId: string;
  status: string;
  provider: string;
  grossAmount: number;
  fee: number;
  netAmount: number;
}

export interface PaymentStrategy {
  processPayment(amount: number, currency: string): Promise<PaymentResult>;
  getName(): string;
}
Provedor FastPay (src/providers/FastPayProvider.ts)
Vai implementar a lógica específica e as taxas do FastPay.
TypeScript
import { PaymentStrategy, PaymentResult } from "../interfaces/PaymentStrategy";

export class FastPayProvider implements PaymentStrategy {
  public getName(): string {
    return "FastPay";
}

public async processPayment(amount: number, currency: string): Promise<PaymentResult> {
  // 1. Montagem do Payload Específico
  const payload = {
      transaction_amount: amount,
      currency: currency,
      payer: { email: "cliente@teste.com" }, // Hardcoded para o exemplo
      installments: 1,
      description: "Compra via FastPay"
};

      console.log(`[FastPay] Enviando requisição:`, JSON.stringify(payload));

      // 2. Simulação de chamada de API. Aqui será usado axios/fetch para chamar a URL real
      const mockResponse = {
        id: `FP-${Math.floor(Math.random() * 1000000)}`,
        status: "approved",
        status_detail: "Pagamento aprovado"
      };

      // 3. Cálculo de Taxas (3.49%)
      const fee = Number((amount * 0.0349).toFixed(2));
      const netAmount = Number((amount - fee).toFixed(2));

      // 4. Normalização da Resposta
      return {
        id: Math.floor(Math.random() * 1000), // ID interno
        externalId: mockResponse.id,
        status: mockResponse.status,
        provider: this.getName(),
        grossAmount: amount,
        fee: fee,
        netAmount: netAmount
      };
    }
  }

  Provedor SecurePay (src/providers/SecurePayProvider.ts)
  Implementar a lógica do SecurePay (conversão para centavos e taxa fixa).
  TypeScript
  import { PaymentStrategy, PaymentResult } from "../interfaces/PaymentStrategy";

  export class SecurePayProvider implements PaymentStrategy {
    public getName(): string {
      return "SecurePay";
  }

  public async processPayment(amount: number, currency: string): Promise<PaymentResult> {
  // 1. Montagem do Payload (valor em centavos)
    const payload = {
      amount_cents: Math.round(amount * 100),
      currency_code: currency,
      client_reference: `ORD-${new Date().getFullYear()}1022`
    };

    console.log(`[SecurePay] Enviando requisição:`, JSON.stringify(payload));

    // 2. Simulação de Chamada de API (Mock)
    const mockResponse = {
      transaction_id: `SP-${Math.floor(Math.random() * 100000)}`,
      result: "success"
    };

    // 3. Cálculo de Taxas (2.99% + R$ 0.40)
    // Nota: Em sistemas reais, cuidado com floating point. Usar bibliotecas como decimal.js
    const percentageFee = amount * 0.0299;
    const fixedFee = 0.40;
    const fee = Number((percentageFee + fixedFee).toFixed(2));
    const netAmount = Number((amount - fee).toFixed(2));

    return {
      id: Math.floor(Math.random() * 1000),
      externalId: mockResponse.transaction_id,
      status: mockResponse.result === "success" ? "approved" : "rejected",
      provider: this.getName(),
      grossAmount: amount,
      fee: fee,
      netAmount: netAmount
    };
  }
}

Serviço de Pagamento (src/services/PaymentService.ts)
Aqui é a lógica do negócio (seleção e fallback).

TypeScript
import { PaymentStrategy, PaymentResult } from "../interfaces/PaymentStrategy";
import { FastPayProvider } from "../providers/FastPayProvider";
import { SecurePayProvider } from "../providers/SecurePayProvider";

export class PaymentService {
  private fastPay: PaymentStrategy;
  private securePay: PaymentStrategy;

  constructor() {
    this.fastPay = new FastPayProvider();
    this.securePay = new SecurePayProvider();
  }

  public async process(amount: number, currency: string): Promise<PaymentResult> {
    let primaryProvider: PaymentStrategy;
    let secondaryProvider: PaymentStrategy;

    // Lógica de Seleção
    if (amount < 100) {
      primaryProvider = this.fastPay;
      secondaryProvider = this.securePay;
    } else {
      primaryProvider = this.securePay;
      secondaryProvider = this.fastPay;
    }

    try {
      console.log(`Tentando processar com ${primaryProvider.getName()}`);
      // Para testar o fallback, você pode lançar um erro proposital aqui
      // if (primaryProvider.getName() === 'SecurePay') throw new Error("Simulação de Erro");
      
      return await primaryProvider.processPayment(amount, currency);
    } catch (error) {
      console.error(`Erro com ${primaryProvider.getName()}. Tentando fallback para ${secondaryProvider.getName()}...`);
      try {
        return await secondaryProvider.processPayment(amount, currency);
      } catch (fallbackError) {
        throw new Error("Todos os provedores de pagamento falharam.");
      }
    }
  }
}

Aplicação (src/app.ts)

TypeScript
import express, { Request, Response } from 'express';
import { PaymentService } from './services/PaymentService';

const app = express();
app.use(express.json());

const paymentService = new PaymentService();

app.post('/payments', async (req: Request, res: Response) => {
  try {
    const { amount, currency } = req.body;

    if (!amount || !currency) {
      return res.status(400).json({ error: "Amount e Currency são obrigatórios" });
    }

    const result = await paymentService.process(Number(amount), currency);
    return res.json(result);

  } catch (error: any) {
    return res.status(500).json({ error: error.message });
  }
});

const PORT = 3000;
app.listen(PORT, () => {
  console.log(`PayFlow rodando na porta ${PORT}`);
});

3. Containerização (Docker)
Montagem do arquivo chamado dockerfile na raiz:

Dockerfile
# Imagem base leve do Node
FROM node:18-alpine

# Diretório de trabalho
WORKDIR /usr/src/app

# Copiar arquivos de dependência
COPY package*.json ./

# Instalar dependências
RUN npm install

# Copiar o restante do código
COPY

# Instalar TypeScript globalmente para compilar (ou usar ts-node)
RUN npm install -g typescript ts-node

# Expor a porta
EXPOSE 3000

# Comando para rodar
CMD ["ts-node", "src/app.ts"]

Criação do arquivo Docker-compose.yml:

Yaml
version: '3.8'
services:
  payflow-api:
    build: .
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=development
    volumes:
      - .:/usr/src/app

4. Execução (arquivo Readme)
Para rodar este projeto:

•	Pré-requisito: Certifique-se de ter o Docker e Docker Compose estejam instalados.

•	Inicializar o projeto:
o	Criar um arquivo package.json (npm init -y) e instale suas dependências:
	npm install express
	npm install -D typescript ts-node @types/express @types/node
o	Execute o Docker: No terminal na raiz do projeto, execute:
	Bash
	docker-compose up --build

o	Testar a API: Para testar, utilize o cURL ou Postman.
	Cenário 1 (SecurePay - valor >= 100):
Bash
curl -X POST http://localhost:3000/payments \
-H "Content-Type: application/json" \
-d '{"amount": 120.50, "currency": "BRL"}'

Espera-se provedor SecurePay e taxa ~4.01

	Cenário 2 (FastPay - valor < 100):
Bash
curl -X POST http://localhost:3000/payments \
-H "Content-Type: application/json" \
-d '{"amount": 50.00, "currency": "BRL"}'

Espera-se provedor FastPay e taxa baseada em 3.49%
