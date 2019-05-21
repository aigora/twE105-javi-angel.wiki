Datacoches es un programa unido a la franquicia de talleres que gestiona toda la información importante para la administración del negocio.

Hemos desarrollado estructuras de datos que se almacenan en siete ficheros distintos, solapándose algunas con otras ya que se comparten datos entre ellas, los cuales pueden accederse y manipularse al antojo del usuario.
Las opciones que hemos implementado incluyen todo lo necesario para este tipo de negocios (Datos del cliente y su vehículo, fechas de las citas, los trabajos requeridos en cada coche, listado de precios de cada operación, administración y creación de cuentas de usuario...).

La forma en la que hemos estructurado las cuentas de los usuarios hace que se pueda distinguir entre clientes corrientes y administradores, estos últimos siendo los empleados del taller, que accederán a un menú especial con más opciones que el de los clientes que permiten modificar y ver todos los datos almacenados en los ficheros.
En el caso de la interfaz de usuario para los clientes, solo se permitirán hacer reservas y otras opciones más mundanas como crear usuarios.

**FICHEROS**
Los ficheros se leen como se leerían los datos de una estructura typedef.
Este sería un ejemplo de dos clientes guardados en el fichero de vehículos del programa: 

Laura Gómez Serranillo,Opel,Astra H,1378FTS,128659/3;1,6,3;2,4,2;3,10,1
Jorge Martínez Bris,Fiat,Punto,7337BDS,300001/3;1,5,3;3,7,1;3,8,1

Los datos van en el orden de como se definió la estructura en el código (Nombre, Marca, Modelo, Matrícula, kilometraje y datos de la zona de reparación, operación que requiere, estado en el que se encuentre y demás datos).
Todos los ficheros siguen este prototipo de lectura y asignación de información, permitiendo una implementación sencilla en las funciones a lo largo del código.

**FUNCIONES**

Una vez iniciado el programa, el usuario es dirigido a la función de 'int IniciarSesion(char *user);' , la cual, en base a si el usuario que inicia sesión es administrador o cliente, redirige a este a su respectivo menú. 'MenuEmpleado(user)' en caso del administrador y 'MenuCliente(user)' en el de cliente.
Dentro de estas dos funciones, hay anidadas otras funciones para cada uno de los procesos del programa, de modo que el código principal queda fácil de leer, dejando los procesos complicados aislados en sus respectivas funciones.
Aquí un ejemplo del código de uno de los menús del programa.
                
                     case '1':
                        DatosVehiculo();
	    		break;
	    	    case '2':
	    		ConsultarEstado(x, user);
			break;
	    	    case '3':
		    	AnadirOrden();
			break;
    		    case '4':
	    		CrearEmpleado();
		    	break;
		    case '5':
	    		CrearCliente();
		    	break;
		    case '6':
		    	CrearVehiculo();
		    	break;
		    case '7':
		    	CrearCita(x, user);
		    	break;
		    case '8':
		    	Calendario();
		    	break;
		    case '9':
		    	ListadoPrecios();
		    	break;
		    case '0':
		    	animacionCerrarSesion();
		    	break;





**Inicio del programa:**
Tras la animación de inicio, se muestra al usuario este menú de inicio de sesión

Aquí puedes ver una demostración del funcionamiento del programa desde la perspectiva de un cuenta de administrador:


[Funcionamiento Empleado](https://www.youtube.com/watch?v=Vl9EurI3GME&feature=youtu.be)


Y aquí del menú de cliente:

[Funcionamiento Cliente](https://www.youtube.com/watch?v=-4tzg4Jq_Qg&feature=youtu.be)
