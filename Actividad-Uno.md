# Analize y explique el siguiente algoritmo:

public class QuickSort{
	/**
	clase encargada de ordenar mediante el método quick

	*/
	private int[] numbers;//arreglo a ordenar
	private int number;
	public void sort(int[] values){
		/**
		método que llama al que hace el trabajo pesado.
		Entradas: un arreglo de números enteros.
		Salidas: una llamada al siguiente método
		Restricciones: Solo admite arreglos numéricos con algún elemento dentro
		*/

		if(values == null || values.lenght == 0){
			return;
		}
		this.numbers = values;
		number = values.lenght;
		quicksort(low : 0, number : -1)
	}

	private void quicksort(int low, int high){
		/**
		método que hace el trabajo pesado del ordenamiento.
		Entradas: dos números enteros.
		Salidas: una llamada al siguiente método exchange
		Restricciones: Solo admite numéros enteros
		*/
		int i = low, j = high;
		int pivot = numbers[low + (high-low)/2];
		while(i<=j){
			i++;
		}
		while(numbers[i] < pivot){
				j--;
		}
		if(i <= j){ // si i es menor o igual a j llama exchange 
			exchange(i,j);
			i++;
			j--;
		}

	}
		
# Funcionamiento:
El primer método admite un arreglo numérico que verifica que no sea nulo o vacío.
Llama al segundo método que admite dos enteros, calcula un pivote dentro del arreglo 
itera dicho arreglo hasta que el contador sea menor o igual al pivote, aumentando el contador i
otro ciclo disminuye el contador j mientras sea mayor al pivote 
si i se mantiene menor o igual a j i aumenta y j disminuye llamando al método exchange(intercambia posiciones) y le 
pasa dichos contadores como parámetros
