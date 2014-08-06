# Constructor Copia:
class pareja
{
   // Datos miembro de la clase "pareja"
   int a, b; 

   public:
      // Constructor
      pareja(int a2=0, int b2=0) : a(a2), b(b2) {}

      // Constructor copia:
      pareja(const pareja &p);

      // Funciones miembro de la clase "pareja"
      void Lee(int &a2, int &b2);
      void Guarda(int a2, int b2);    
};

// Definición del constructor copia:
pareja::pareja(const pareja &p) : a(p.a), b(p.b) {}

Para crear objetos usando el constructor copia se procede como sigue:
int main()
{
   pareja par1(12, 32)
   pareja par2(par1); // Uso del constructor copia: par2 = par1
   int x, y;
   
   par2.Lee(x, y);
   cout << "Valor de par2.a: " << x << endl;
   cout << "Valor de par2.b: " << y << endl;

   return 0;
}
----------------------------------------------------------------------------------------
