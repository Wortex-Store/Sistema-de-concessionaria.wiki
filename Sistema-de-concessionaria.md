# Sistema de Concessionaria

🔗 **Aqui você irá encontrar todas as exports disponíveis no sistema de concessionaria!**

### wortexDealer

```lua
-- Pegar a capacidade do porta malas de um veículo
exports['wortexDealer']:getVehicleTrunk(model)
-- (Server-Side) [ model:string|number ]
-- Retorno: number (capacidade) ou nil

-- Retorna uma garagem com vaga disponível para a conta
exports['wortexDealer']:getFreeGarage(conta)
-- (Server-Side) [ conta:string ]
-- Retorno: string (nome da garagem) ou false

-- Adicionar um veículo na conta
exports['wortexDealer']:AddCar(conta, veiculo, dias, valor, color)
-- (Server-Side)
-- [ conta:string, veiculo:number, dias:number, valor:number, color:table ]
-- Retorno: true (sucesso) ou false (falha)
-- Exemplo: exports['wortexDealer']:AddCar('Black', 550, 5, 50000, {255, 255, 255})

```