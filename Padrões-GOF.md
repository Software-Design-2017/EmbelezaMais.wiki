# Padrões GOF

## Criacionais

## Estrturais

## Comportamentais
### Template method
**Quem implementou:** Django
	
<p align="justify">Ao utilizarmos as Class-based generic views importada do próprio framework Django,o padrão estrutural _Templete Method_ foi aplicado. Entretanto em Python/Django o padrão não é aplicado em sua essência purista, pois permite sobreescrita do método que realiza a função do template.</p>

**Onde foi encontrado:**

<p align="justify">A utilização no projeto da Class-based generic views ocorreu nas models onde foi necessário a criar, editar e listar objetos. Na classe models de serviço é possível verificar a implementação deste método. O método responsável por definir a ordem na qual os outros métodos da classe devem ser chamados é o método as_view() que é chamando no arquivo <i>urls.py.</i></p>
