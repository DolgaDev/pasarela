# Pasarela de pagos

Proyecto de la Diplomatura Blockchain (Desarrollo de Aplicaciones y DApps). Contratos en Foundry y frontend en `frontend/` (Next.js).

## Lab 2: token de pago USDG (DolgaToken)

ERC-20 que la pasarela usa como medio de pago. Está desplegado y verificado en **Base Sepolia** (chain id 84532).

| Dato | Valor |
|---|---|
| Contrato | [`0x7054f7fB18f2f1942eE2B4dB91B48a809F50900F`](https://base-sepolia.blockscout.com/address/0x7054f7fB18f2f1942eE2B4dB91B48a809F50900F) |
| Verificación | [Sourcify](https://repo.sourcify.dev/84532/0x7054f7fB18f2f1942eE2B4dB91B48a809F50900F) `exact_match` |
| Fuente | [`src/PagoToken.sol`](src/PagoToken.sol) |
| Tests | [`test/PagoToken.t.sol`](test/PagoToken.t.sol) (14 tests) |
| Deploy | [`script/DeployPagoToken.s.sol`](script/DeployPagoToken.s.sol) |
| Reporte de gas | [`gas-token.txt`](gas-token.txt) |

### Decisiones de diseño (Parte B)

**Nombre y símbolo: `DolgaToken` / `USDG`.**
El nombre identifica al proyecto. El símbolo va en mayúsculas, como en todos los tickers (USDC, DAI), y sugiere un token de pago denominado en dólares. El mismo nombre se pasa a `ERC20Permit`, porque forma parte del dominio EIP-712: si no coincide con el del ERC-20, las firmas de `permit` que arman las wallets no validan.

**Decimales: 6.**
Es un token de pagos, así que sigue la convención de USDC y USDT. Los montos se leen como dinero (1 USDG = 1.000.000 unidades mínimas) y la pasarela puede convivir con esas stablecoins sin convertir escalas. Seis decimales alcanzan de sobra para precios y comisiones: la unidad mínima es una millonésima de token. Los decimales no cambian ninguna cuenta del contrato, solo cómo se muestran los montos: en scripts y tests los montos se escriben en unidades mínimas (`100e6`), y en el frontend se usa `parseUnits(x, 6)` / `formatUnits(x, 6)`, nunca `parseEther`.

**Suministro inicial: 1.000.000 USDG, al owner.**
El constructor acuña todo el suministro inicial a `initialOwner`, que es la cuenta que despliega. Desde ahí se reparten tokens a usuarios y comercios de prueba con `transfer`.

**¿El owner puede acuñar más? Sí, con un tope.**
Se mantiene `mint` porque la pasarela necesita emitir tokens después del deploy. El riesgo que agrega:

- **Centralización:** el owner puede emitir y diluir a quienes tienen el token.
- **Punto único de falla:** si roban la clave del owner, se puede emitir y gastar tokens nuevos.
- **Supply impredecible** para los comercios que lo aceptan.

Mitigación aplicada: `ERC20Capped` con un **tope inmutable de 10.000.000 USDG**. Ningún `mint`, ni siquiera el del constructor, puede superarlo (revierte con `ERC20ExceededCap`). En producción además el owner debería ser una multisig (por ejemplo Safe) o un timelock, no una wallet sola.

**Cambios respecto de la base de la clase:** se agregó `ERC20Capped`, así que el constructor recibe un tercer parámetro, `maxSupply`, y se personalizaron el nombre, el símbolo y el script de deploy.

### Comandos

```shell
forge build
forge test -vv
forge test --gas-report | tee gas-token.txt

# Simulación del deploy (no envía transacciones)
forge script script/DeployPagoToken.s.sol --rpc-url base_sepolia --account curso-dapps

# Deploy real
forge script script/DeployPagoToken.s.sol --rpc-url base_sepolia --account curso-dapps --broadcast
```

La clave privada vive solo en el keystore cifrado de Foundry (`curso-dapps`). Nunca va en el repo ni en `.env`.
