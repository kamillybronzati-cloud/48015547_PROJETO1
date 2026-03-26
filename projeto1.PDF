from datetime import datetime, timedelta

# função para calcular
def calcular_montante(capital, taxa, meses):
    taxa = taxa / 100
    return capital * (1 + taxa) ** meses

# entradas
tipo = input("Escolha o tipo de investimento (CDB ou LCI): ")

capital = float(input("Digite o capital inicial: "))
taxa = float(input("Digite a taxa de juros (% ao mês): "))
meses = int(input("Digite o número de meses: "))

# data atual
data_atual = datetime.now()

# vencimento (30 dias por mês - simples)
data_vencimento = data_atual + timedelta(days=meses * 30)

# cálculo
montante = calcular_montante(capital, taxa, meses)

input("\nPressione Enter para calcular...")

# saída
print("\n--- RESULTADO ---")
print("Tipo:", tipo)
print("Capital: R$ {:.2f}".format(capital))
print("Taxa: {:.2f}% ao mês".format(taxa))
print("Meses:", meses)
print("Montante final: R$ {:.2f}".format(montante))
print("Data da aplicação:", data_atual.strftime("%d/%m/%Y"))
print("Data de vencimento:", data_vencimento.strftime("%d/%m/%Y"))