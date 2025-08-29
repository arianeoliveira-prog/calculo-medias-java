# calculo-medias-java
import java.util.Scanner;

public class SistemaEscolar {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        double[] notas = new double[8];

        // Entrada das notas
        System.out.println("Digite as 8 notas do aluno:");
        for (int i = 0; i < notas.length; i++) {
            System.out.print("Nota " + (i + 1) + ": ");
            notas[i] = sc.nextDouble();
        }

        // Cálculo das médias bimestrais (cada bimestre = 2 notas)
        double[] bimestres = new double[4];
        for (int i = 0; i < 4; i++) {
            bimestres[i] = (notas[i*2] + notas[i*2 + 1]) / 2.0;
        }

        // Cálculo das médias semestrais (cada semestre = 2 bimestres)
        double semestre1 = (bimestres[0] + bimestres[1]) / 2.0;
        double semestre2 = (bimestres[2] + bimestres[3]) / 2.0;

        // Média final
        double mediaFinal = (semestre1 + semestre2) / 2.0;

        // Saída dos resultados
        System.out.println("\n--- Resultados ---");
        System.out.println("1º Bimestre: " + bimestres[0]);
        System.out.println("2º Bimestre: " + bimestres[1]);
        System.out.println("1º Semestre: " + semestre1);

        System.out.println("3º Bimestre: " + bimestres[2]);
        System.out.println("4º Bimestre: " + bimestres[3]);
        System.out.println("2º Semestre: " + semestre2);

        System.out.println("\nMédia Final: " + mediaFinal);

        sc.close();
    }
}
