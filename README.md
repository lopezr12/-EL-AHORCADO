# -EL-AHORCADO
TIPICO JUEGO DEL AHORCADO
SIRVE PARA DIVERTIRSE CON TUS AMIGOS JUGANDO, TIENE VARIAS PALABRAS Y TODAVIA SE LE PUEDEN AGREGAR MAS DEPENDE DEL GUSTO 
AYUDA EL DESESTRES POR TRABAJO Y DIVERSION
import random
import string 

from palabras import palabras
from ahorcado_diagramas import vidas_diccionario_visual

def obtener_palabra_válida(palabras):
    palabra = random.choice(palabras)  # seleccionar una palabra al azar de la lista

    #si la palabra contiene un guion o un espacio,
    #seguir seleccionando una palabra al azar
    while '-' in palabra or ' ' in palabra:
        palabra = random.choice(palabras)
    return palabra.upper()

def ahorcado():
    print ("¡Bienvenido al juego del Ahorcado!")
    palabra = obtener_palabra_válida(palabras)
    letras_por_adivinar = set(palabra)  # conjunto de letras de la palabra que deben ser adivinadas
    abecedario = set(string.ascii_uppercase)  # conjunto de letras en el abecedario
    letras_adivinadas = set()  # letras que el jugador ha adivinado durante el juego 

    vidas = 7 
    #obtener respuesta de usuario mientras existan 
    #letras pendientes y al jugador le queden vidas 
    while len(letras_por_adivinar) > 0 and vidas > 0: 
        #letras adivinadas 
        # ' '.join(['a', 'b', 'c']) --> 'a b c'
        print(f"Te quedan {vidas} vidas y has usado estas letras: {' '.join(letras_adivinadas)}")

        # ESTADO ACTUAL DE LA PALABRA QUE EL JUGADOR TIENE QUE ADIVINAR (POR EJEMPLO: H- LA)
        PALABRA_LISTA = [letra if letra in letras_adivinadas else '-' for letra in palabra]
        print(vidas_diccionario_visual[vidas]) #MOSTRAR ESTADO DEL AHORCADO 
        print(f"La palabra es: {' '.join(PALABRA_LISTA)}") # MOSTRAR LAS LETRAS SEPARADAS POR UN ESPACIO

        #EL USUARIO ESCOJE DE NUEVO UNA LETRA
        letra_usuario = input("Escoge una letra: ").upper()
        #SI LA LETRA ESCOGIDA POR EL USUARIO ESTA EN EL ABECEDARIO Y NO ESTA EN EL CONJUNTO DE LETRAS QUE YA SE HAN INGRESADO,
        #SE AÑADE LA LETRA AL CONJUNTO DE LETRAS ADIVINADAS
        if letra_usuario in abecedario - letras_adivinadas:
            letras_adivinadas.add(letra_usuario)
            #si la letra esta en la palabra,quitar la letra
            #del conjunto de letras pendientes por adivinar.
            if letra_usuario in letras_por_adivinar:
                letras_por_adivinar.remove(letra_usuario)
                print('')
            # si la letra no esta en la palabra , quitar una vida

            else:
                vidas= vidas - 1
                print(f"\nTu letra, {letra_usuario} no esta en la palabra.")
                #si la letra escogida por el usuario ya fue ingresada, mostrar un mensaje
        elif letra_usuario in letras_adivinadas:
            print("\nYa has escogido esa letra. Por favor escoge una letra nueva.")     
        else:
            print("\nEsa letra no es válida.")

            # el juego llega a esta linea cuando se agotan las vidas del jugador
            #  o cuando el jugador adivina todas las letras de la palabra
    if vidas == 0:
        print(vidas_diccionario_visual[vidas])
        print(f"¡ahorcado! La palabra era: {palabra}")
    else:
        print(f"¡Felicidades! Has adivinado la palabra {palabra}!")     

if __name__ == '__main__':
    ahorcado()  
