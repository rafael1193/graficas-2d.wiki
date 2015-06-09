# Graficas2D.Control

## Ejemplo de uso

El siguiente código de ejemplo genera el intervalo [0,200] de la función "y=3*x" calculando un punto por unidad de x. Especifica que debe dibujarse, que tiene grosor 3 y color Color.AliceBlue. Finalmente crea un objeto Papel2, el control que dibuja las funciones (via GDI+), y añade la función.

¡Es impotante establecer func.Dibujar = true para que la función se vea!

    Funcion2D func = new Funcion2D();
    CalculadoraInfija calc = new CalculadoraInfija();
    calc.DefinirVariable("x", 0);
    
    func.Puntos = new System.Drawing.PointF[200];
    
    for (int i = 0; i < 200; i++)
    {
        func.Puntos[i].X = i;
        func.Puntos[i].Y = (float)calc.EvaluarExpresion("3*x");
        calc.ModificarVariable("x", i);
    }
    
    func.Grosor = 3f;
    func.ColorLinea = System.Drawing.Color.AliceBlue;
    func.Dibujar = true;
    
    Papel2 papel = new Papel2();
    papel.Funciones.Add(func);

_Este código se encuentra también en el archivo Ejemplo.cs en Graficas2D.Control_
