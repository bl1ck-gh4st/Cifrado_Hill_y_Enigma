# Sistema Híbrido Hill + Enigma

Proyecto web de criptografía inspirado en el Cifrado Hill y la máquina Enigma.

El sistema permite:

- Encriptar mensajes
- Desencriptar mensajes
- Configurar rotores tipo Enigma
- Ver el proceso matemático paso a paso
- Mantener espacios en el texto
- Visualizar matrices y fórmulas

---

# Tecnologías utilizadas

- HTML5
- CSS3
- JavaScript

---

# Funcionamiento del sistema

El sistema combina dos métodos:

## 1. Cifrado Hill

Se usa la matriz:

\[
K =
\begin{bmatrix}
3 & 3 \\
2 & 5
\end{bmatrix}
\]

Fórmula:

\[
C = K \cdot P \mod 26
\]

Donde:

- `P` = vector del mensaje
- `K` = matriz clave
- `C` = texto cifrado

---

## 2. Rotores tipo Enigma

Después del cifrado Hill, los valores pasan por 3 rotores configurables.

Fórmula:

\[
R(x) = x + r \mod 26
\]

Cada rotor desplaza las letras usando un valor numérico.

---

# Características

- Interfaz moderna
- Compatible con navegador
- Mantiene espacios
- Explicación matemática
- Tabla paso a paso
- Configuración de rotores
- Encriptación reversible

---

# Cómo usar

## Encriptar

1. Escribir un mensaje
2. Configurar los rotores
3. Presionar **Encriptar**

---

## Desencriptar

1. Pegar el mensaje cifrado
2. Usar los mismos rotores
3. Presionar **Desencriptar**

---

# Ejemplo

## Texto original

```txt
ALGEBRA LINEAL
# Cifrado_Hill_y_Enigma
# Cifrado_Hill_y_Enigma
