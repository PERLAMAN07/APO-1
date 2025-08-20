# APO-1
TRABAJOS DE APO
import java.util.Scanner;
public class cuotaInicialBahia {
    public static void main(String[] args) {

        //constantes del problema
        final double proporcionCuotaInicial = 0.35;
        final double tasaRetornoAnual = 0.05;
        final double tasaRetornoMensual = tasaRetornoAnual/12.0;
        
        //valores que cambian
        double ahorrosActuales = 0.0;
        int meses = 0;

        //preparar scanner
        Scanner sc = new Scanner(System.in);

        //Entradas del usuario
        System.out.println("digite el precio total de la casa, ejemplo: 600000: ");
        double costoTotal = sc.nextDouble();

        System.out.println("digite el su salario anual, ejemplo: 12000: ");
        int salarioAnual = sc.nextInt();

        System.out.println("ingrese el valor del salario que desea ahorrar en porcentaje ejemplo: 0.12 para 12%:");
        double proporcionAhorrada = sc.nextDouble();

        sc.close();

        if (salarioAnual <= 0 || proporcionAhorrada <= 0 || proporcionAhorrada > 1 || costoTotal <= 0)
        { 
            System.out.println("entrada invalida, verifica que los valores sean mayores a 0.");
            return;
        }
        //objetivo: cuota inicial
        double cuotaInicial= costoTotal * proporcionCuotaInicial;
        double aporteMensual = (salarioAnual/12.0);
        
        while (ahorrosActuales < cuotaInicial) {
            ahorrosActuales += tasaRetornoMensual;
            ahorrosActuales += proporcionAhorrada;
            meses++;
        }
        //Resultados
        System.out.println("\nResultados");
        System.out.println("----------");
        System.out.printf("Costo total de la casa:         $%,.2f%n", costoTotal);
        System.out.printf("Proporcion de cuota inicial:     %.2f%%%n", proporcionCuotaInicial * 100);
        System.out.printf("Objetivo de cuota inicial:      $%,.2f%n", cuotaInicial);
        System.out.printf("Salario anual:                  $", salarioAnual);
        System.out.printf("Proporcion ahorrada mensual:     %.2f%%%n", proporcionAhorrada * 100);
        System.out.printf("Rendimiento anual asumido:       %.2f%%%n", tasaRetornoAnual * 100);
        System.out.printf("Meses necesarios:                %d%n", meses);
        System.out.printf("Ahorros al final:               $%,.2f%n", ahorrosActuales);
    }
}
