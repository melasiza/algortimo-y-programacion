# algortimo-y-programacion
Proceso Ordenamientos_Completos
	// ALgoritmo que muestre los métodos de ordenamiento 
	Definir n, i, op, continuar Como Entero
    Definir j, aux, men, temp, salto Como Entero
	Escribir "Ingrese el tamaño del arreglo:"
    Leer n
    Dimension A[n]
    Escribir "--- INGRESO DE ELEMENTOS ---"
    Para i <- 1 Hasta n Hacer
        Escribir "Ingrese el elemento ", i, ":"
        Leer A[i] 
	FinPara
	
  Repetir
        Para i <- 1 Hasta n Hacer
            A[i] <- A[i]
        FinPara
        // ===================================================================
		Escribir " "
        Escribir "-------------- MÉTODOS DE ORDENAMIENTO -------------"
        Escribir "1. Burbuja"
        Escribir "2. Selección"
        Escribir "3. Inserción"
        Escribir "4. QuickSort"
        Escribir "5. Shell Sort"
        Escribir "6. Salir"
        Escribir "----------------------------------------------------"
        Escribir "Elija una opción (1-6):"
        Leer opcion
		
   Segun opcion Hacer
			
  Caso 1:
                // ===== MÉTODO BURBUJA =====
                Escribir "--- Ejecutando Burbuja ---"
                Para i <- 1 Hasta n-1 Hacer
                    Para j <- 1 Hasta n - i Hacer
                        Si A[j] > A[j+1] Entonces
                            aux <- A[j]
                            A[j] <- A[j+1]
                            A[j+1] <- aux
                        FinSi
                    FinPara
                FinPara
                Escribir "Arreglo ordenado (Burbuja):"
                Para i <- 1 Hasta n Hacer
                    Escribir Sin Saltar A[i], " "
                FinPara
                Escribir ""
				
   Caso 2:
				Escribir "--- Ejecutando Selección ---"
                Para i <- 1 Hasta n-1 Hacer
                    men <- i
                    Para j <- i+1 Hasta n Hacer
                        Si A[j] < A[men] Entonces
                            men <- j
                        FinSi
                    FinPara
                    Si men <> i Entonces
                        aux <- A[i]
                        A[i] <- A[men]
                        A[menor] <- aux
                    FinSi
                FinPara
                Escribir "Arreglo ordenado (Selección):"
                Para i <- 1 Hasta n Hacer
                    Escribir Sin Saltar A[i], " "
                FinPara
                Escribir " "
				
  Caso 3:
                // ===== MÉTODO INSERCIÓN =====
                Escribir "--- Ejecutando Inserción ---"
                Para i <- 2 Hasta n Hacer
                    aux <- A[i]
                    j <- i - 1
                    Mientras j > 0 Y A[j] > aux Hacer
                        A[j+1] <- A[j]
                        j <- j - 1
                    FinMientras
                    A[j+1] <- aux
                FinPara
                Escribir "Arreglo ordenado (Inserción):"
                Para i <- 1 Hasta n Hacer
                    Escribir Sin Saltar A[i], " "
                FinPara
                Escribir ""
				
  Caso 4:
                // ===== MÉTODO QUICKSORT (Llama al Subproceso) =====
                Escribir "--- Ejecutando QuickSort ---"
                QuickSort(A, 1, n)
                Escribir "Arreglo ordenado (QuickSort):"
                Para i <- 1 Hasta n Hacer
                    Escribir Sin Saltar A[i], " "
                FinPara
                Escribir ""
				
  Caso 5:
                // ===== MÉTODO SHELL SORT =====
				Escribir "--- Ejecutando Shell Sort ---"
				salto <- Trunc(n / 2)
				Mientras salto > 0 Hacer
					Para i <- salto + 1 Hasta n Hacer
						temp <- A[i]
						j <- i - salto
						Mientras j >= 1 Y A[j] > temp Hacer
							A[j + salto] <- A[j]
							j <- j - salto
						FinMientras
						A[j + salto] <- temp
					FinPara
					salto <- Trunc(salto / 2)  
				FinMientras
				Escribir "Arreglo ordenado (Shell Sort):"
				Para i <- 1 Hasta n Hacer
					Escribir Sin Saltar A[i], " "
				FinPara
				Escribir " "
				
  Caso 6:
                Escribir "Saliendo del programa..."
				
  De Otro Modo:
                Escribir "Opción no válida. Intente de nuevo."
        FinSegun
		
   Si opcion <> 6 Entonces
            Escribir ""
            Escribir "¿Desea ordenar nuevamente con otro método? (1=Sí / 0=No):"
            Leer continuar
        SiNo
            continuar <- 0
        FinSi
    Hasta Que continuar = 0 O opcion = 6
FinProceso

SubProceso QuickSort(A Por Referencia, izquierda, derecha)
    Definir i, j, pivote, aux Como Entero
	i <- izquierda
    j <- derecha
    pivote <- A[Trunc((izquierda + derecha) / 2)]  
	
 Repetir
        Mientras A[i] < pivote Hacer
            i <- i + 1
        FinMientras
        Mientras A[j] > pivote Hacer
            j <- j - 1
        FinMientras
		
   Si i <= j Entonces
            aux <- A[i]
            A[i] <- A[j]
            A[j] <- aux
            i <- i + 1
            j <- j - 1
        FinSi
    Hasta Que i > j
	
Si izquierda < j Entonces
        QuickSort(A, izquierda, j)
    FinSi
    Si i < derecha Entonces
        QuickSort(A, i, derecha)
    FinSi
FinSubProceso
