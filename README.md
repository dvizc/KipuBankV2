# KipuBankV2

## Descripción General y Mejoras

**KipuBankV2** es una versión mejorada del contrato `KipuBank`, diseñado para manejar depósitos y retiros de **ETH** y **ERC-20 tokens**, con contabilidad interna en USD (6 decimales).  

Las mejoras principales incluyen:

- **Control de acceso basado en roles:** Solo administradores pueden añadir nuevos tokens, cambiar feeds o rescatar fondos.  
- **Soporte multi-token:** Permite manejar ETH y tokens ERC-20 de forma segura.  
- **Oráculo de Chainlink:** Convierte valores de ETH y tokens a USD para controlar límites de depósito (`bankCap`) y retiro (`maxWithdraw`).  
- **Contabilidad interna uniforme:** Todos los balances se registran en USD para comparar diferentes activos de manera coherente.  
- **Seguridad y eficiencia:** Patrones **Checks-Effects-Interactions (CEI)**, `ReentrancyGuard`, y transferencias seguras con `SafeERC20` y `call()`.  
- **Eventos y errores claros:** Eventos indexados (`Deposited`, `Withdrawn`) y errores personalizados para facilitar auditoría y debugging.  
- **Flexibilidad y extensibilidad:** Nuevos tokens y feeds se pueden añadir dinámicamente con soporte para decimales personalizados.

El motivo de estas mejoras es **hacer el contrato seguro, modular, auditable y preparado para múltiples tipos de activos**, a la vez que permite un control administrativo claro y límites basados en USD.

## Instrucciones de Despliegue e Interacción

###  Despliegue en Remix (Testnet Sepolia)

1. Abre [Remix](https://remix.ethereum.org).  
2. Crea un archivo `KipuBankV2.sol` y copia todo el código del contrato.  
3. Compila usando **Solidity 0.8.20** y activa optimización (200 runs).  
4. Conéctate a MetaMask en la red **Sepolia Testnet**.  
5. En el apartado **Deploy**, ingresa los parámetros:

_bankCapUSD = 1000000000 // Bank cap en USD con 6 decimales
_maxWithdrawUSD = 50000000 // Límite de retiro por tx en USD con 6 decimales
_ethUsdFeed = 0x694AA1769357215DE4FAC081bf1f309aDC325306 // Chainlink ETH/USD Sepolia


6. Presiona **Deploy** y confirma la transacción en MetaMask.

###  Interacción Básica

- **Depositar ETH:** Usa `depositETH()` y envía ETH en el campo **Value**.  
- **Retirar ETH:** Usa `withdrawETH(amount)` respetando el límite `maxWithdrawUSD`.  
- **Depositar ERC-20:** Primero aprueba el token con `approve(contract, amount)`, luego llama a `depositERC20(token, amount)`.  
- **Retirar ERC-20:** Usa `withdrawERC20(token, amount)` respetando el límite USD.  
- **Consultar balances:** `balanceOf(token, user)` devuelve saldo por token.  
- **Ver saldo del contrato:** `contractBalance(token)` devuelve el saldo total de ETH o token.


##  Notas de Diseño y Trade-offs

- **Seguridad:** Se aplicó el patrón CEI, `ReentrancyGuard`, y `SafeERC20`.  
- **Contabilidad en USD:** Se eligió para unificar la comparación entre diferentes tokens y ETH.  
- **Control centralizado:** Se mantiene `Ownable` para la gestión de tokens y feeds; en un sistema real podría implementarse DAO.  
- **Simplicidad y gas:** Se usan mappings anidados para balances, evitando estructuras complejas.  
- **Extensibilidad:** Nuevos tokens y feeds se pueden añadir dinámicamente sin afectar los depósitos existentes.

Este enfoque prioriza **seguridad, claridad y extensibilidad** frente a optimizaciones extremas de gas o descentralización completa.

**Dirección del Contrato en Sepolia Testnet:**
> [https://sepolia.etherscan.io/tx/0x3608f1aca90768e7455dba2fcd5e518ccca75f69740584486e795cc128c370d4]