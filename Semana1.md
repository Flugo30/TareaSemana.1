
# Ejercicio 1: Vehiculo y Automovil – upcast
Defina `Vehiculo` (base) y `Automovil` (derivada). En `main` cree un `Automovil` y asígnelo a un puntero (o referencia) a `Vehiculo`. Justifique en comentarios por qué es upcast y es seguro.

```cpp
#include <iostream>
using namespace std;

// Escriba aquí la clase Vehiculo
class vehiculo {
public:
    virtual string sonido() {

        cout<<"fiuun"<<endl;
    }
};

// Escriba aquí la clase Automovil
class Automovil : public vehiculo {
  public:
    virtual string sonido() {
        cout<<"run"<<endl;
    }
};

int main() {
    // Escriba aquí: crear Automovil y upcast a Vehiculo*
Automovil a;
    vehiculo* v=&a;
  
// justificacion
// Porque el derivado contiene toda la informacion de la base.
    ///el puntero apunta a la direccion de la memoria asi que copia de manera adecuada la informacion
    return 0;
}

```
# Ejercicio 2: Jerarquía de 3 niveles

Escriba una jerarquía base → derivada1 → derivada2. En `main` realice upcast en cada nivel a la clase base y llame un método definido en la base.

```cpp
#include <iostream>
using namespace std;
#include <string>
// Base
class vehiculo {
protected:
    string marca;
public:
    vehiculo(string m1) {
        marca = m1;
    }
    virtual void mostrarinfo() {
        cout << "Vehiculo de marca: " << marca << endl;
    }
};
// Derivada 1
    class Automovil : public vehiculo {
    private:
        int puertas;

    public:
        Automovil(string m1, int p1): vehiculo(m1){
        puertas = p1;
    }
        void mostrarInfo() {
            cout << "Automovil de marca: " << marca << " con " << puertas << " puertas." << endl;
        }
    };


//Derivada 2
    class Camion : public Automovil {
    private:
        double capacidadCarga;
    public:
        Camion(string m1, int p1, double carga1): Automovil(m1, p1) {
            capacidadCarga = carga1;
        }
        void mostrarInfo() {
            cout << "Camion de marca: " << marca << ", capacidad de carga: " << capacidadCarga << " toneladas." << endl;
        }
    };




int main() {

    Camion c("Volvo", 2, 15.0);
    // Upcast nivel 1: Camion → Automovil
    Automovil* a = &c;
    a->mostrarInfo();
    // Upcast nivel 2: Camion → Vehiculo
    vehiculo* v = &c;
    v->mostrarinfo();



    return 0;
}

```
# Ejercicio 3: Array de punteros a base
Defina una clase base abstracta `Figura` (con `double area() = 0`) y derive `Circulo` y `Rectangulo`. En `main` use un **array** de punteros `Figura* figuras[MAX]`, agregue figuras y recorra el array mostrando el área. No use `vector`.
```cpp
#include <iostream>
using namespace std;
/*
Defina una clase base abstracta Figura (con double area() = 0) y derive Circulo y Rectangulo. En main use un array
de punteros Figura* figuras[MAX], agregue figuras y recorra el array mostrando el área. No use vector.
 */
class Figura {
public:
    virtual double area() = 0;
};

//-------CIRCULO----------
class Circulo : public Figura {
//area circulo pi*(r*r)
    private:
double radio;
    public:
    Circulo(double radio1) {
        radio = radio1;
    }
    double area() {
        return 3.14*(radio * radio);
    }

};

//---------RECTANGULO-------------------
class Rectangulo : public Figura {
    //area base* altura
    private:
    double base;
    double altura;
public:
    Rectangulo(double base1, double altura1) {
        base = base1;
        altura = altura1;
    }
    double area() {
        return base * altura;
    }
};
//----------------------------------------


int main() {
int MAX=10;
    Figura* figuras[MAX];
    figuras[0] = new Circulo(3.0);
    figuras[1] = new Rectangulo(4.0, 5.0);
    figuras[2] = new Circulo(2.5);

    for (int i = 0; i < 3; i++) {
        cout << "area de figura " << i << ": " << figuras[i]->area() << endl;
    }
    return 0;
}

```