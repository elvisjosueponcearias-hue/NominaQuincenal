# NominaQuincenal
Elvisjosue Lee Ponce Arias (2026-0367).

es una aplicación Windows Forms en C# (con toda su lógica en Form1.cs) que registra empleados, valida sus datos, calcula pagos quincenales con horas extra, incentivo de transporte y deducciones de AFP y SFS según el tipo de contrato, y muestra el resumen acumulado de la nómina en pesos dominicanos.<img width="1293" height="767" alt="Captura de pantalla 2026-12-03 191801" src="https://github.com/user-attachments/assets/a8607100-2105-4d63-88ae-7c8453a97d49" />

Propósito y funcionamiento:

Permite ingresar el nombre del empleado, el tipo de contrato (Fijo o Temporal), el cargo desde un ComboBox (Auxiliar, Técnico, Supervisor o Gerente), las horas trabajadas en la quincena y si recibe incentivo de transporte (RD$ 1,500).
Calcula salario regular (hasta 88 horas), horas extra (por encima de 88 horas con un recargo del 35 %, es decir 1.35), incentivo, bruto, deducciones de AFP (2.87 %) y SFS (3.04 %) sobre regular + extra solo para contratos fijos, y pago neto.
Agrega cada registro a una lista (ListBox), actualiza acumuladores a nivel de formulario y permite ver el resumen con cantidad de empleados y totales de bruto, deducciones y neto en formato RD$ con dos decimales, además de limpiar el formulario o salir.
```[cite: 1, 2].
