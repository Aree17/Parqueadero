# Parqueadero

Primera versión en Java de un sistema de gestión de parqueaderos, creada para practicar la programación orientada a objetos. La versión revisada, con su diagrama de clases, está en [AA_PARQUEADERO](https://github.com/Aree17/AA_PARQUEADERO).

## En qué se basa

El parqueadero tiene pisos con plazas y atiende a dos tipos de clientes:

- **Regulares:** pagan una suscripción y pueden reservar una plaza.
- **Visitantes:** pagan por las horas que usan.

Los supervisores generan las suscripciones y las rentas, y los cajeros cobran las facturas. Los vehículos pueden ser automóviles, motocicletas o bicicletas.

| Concepto | Dónde se usa |
|---|---|
| Herencia | `Persona` y `Vehiculo` son la base de los clientes, los empleados y los tipos de vehículo |
| Interfaz | [`IContrato`](Código_en_Java/IContrato.java) |
| Enumeración | [`MetodoPago`](Código_en_Java/MetodoPago.java) |

## Ejecución

Necesitas un JDK 17 o superior.

```bash
git clone https://github.com/Aree17/Parqueadero.git
cd Parqueadero/Código_en_Java
javac -encoding UTF-8 -d bin *.java
java -cp bin Main
```

[`Main`](Código_en_Java/Main.java) simula la suscripción de un cliente regular y el pago por horas de un visitante.
