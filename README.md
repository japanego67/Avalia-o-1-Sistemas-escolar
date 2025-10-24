# Avalia-o-1-Sistemas-escolar
Código em java sobre um sistema escolar de notas.
import java.util.Scanner;

/**
 * Atividade 01: Simulação de Sistema Escolar - Cálculo de Médias.
 *
 * Este programa recebe 8 notas anuais do aluno, calcula as médias bimestrais,
 * semestrais e a média final, exibindo todos os resultados.
 */
public class SistemaEscolar {

    public static void main(String[] args) {
        // 1. Configuração do Scanner para leitura da entrada do usuário
        Scanner scanner = new Scanner(System.in);

        // 2. Declaração das variáveis para as 8 notas
        double nota1, nota2, nota3, nota4, nota5, nota6, nota7, nota8;

        // 3. Solicita as 8 notas ao usuário
        System.out.println("--- Sistema de Cálculo de Médias Escolares ---");
        System.out.println("Por favor, digite as 8 notas anuais:");

        // Bloco de entrada de dados
        try {
            System.out.print("1ª Nota (1º Bimestre): ");
            nota1 = scanner.nextDouble();

            System.out.print("2ª Nota (1º Bimestre): ");
            nota2 = scanner.nextDouble();

            System.out.print("3ª Nota (2º Bimestre): ");
            nota3 = scanner.nextDouble();

            System.out.print("4ª Nota (2º Bimestre): ");
            nota4 = scanner.nextDouble();

            System.out.print("5ª Nota (3º Bimestre): ");
            nota5 = scanner.nextDouble();

            System.out.print("6ª Nota (3º Bimestre): ");
            nota6 = scanner.nextDouble();

            System.out.print("7ª Nota (4º Bimestre): ");
            nota7 = scanner.nextDouble();

            System.out.print("8ª Nota (4º Bimestre): ");
            nota8 = scanner.nextDouble();

        } catch (java.util.InputMismatchException e) {
            System.err.println("\nErro: Entrada inválida. Por favor, digite apenas números.");
            scanner.close();
            return; // Encerra o programa em caso de erro
        }

        // 4. Cálculo das Médias Bimestrais
        double media1Bimestre = (nota1 + nota2) / 2.0;
        double media2Bimestre = (nota3 + nota4) / 2.0;
        double media3Bimestre = (nota5 + nota6) / 2.0;
        double media4Bimestre = (nota7 + nota8) / 2.0;

        // 5. Cálculo das Médias Semestrais
        // Média do 1º Semestre (Média das médias dos 1º e 2º Bimestres)
        double media1Semestre = (media1Bimestre + media2Bimestre) / 2.0;
        // Média do 2º Semestre (Média das médias dos 3º e 4º Bimestres)
        double media2Semestre = (media3Bimestre + media4Bimestre) / 2.0;

        // 6. Cálculo da Média Final
        // Média Final (Média das médias dos 1º e 2º Semestres)
        double mediaFinal = (media1Semestre + media2Semestre) / 2.0;

        // 7. Exibição dos Resultados (Formatados com 1 casa decimal)
        System.out.println("\n===============================================");
        System.out.println("            RESULTADO DO ALUNO                 ");
        System.out.println("===============================================");

        // 1º Semestre
        System.out.println("--- 1º SEMESTRE ---");
        System.out.printf("  1º Bimestre: %.1f%n", media1Bimestre);
        System.out.printf("  2º Bimestre: %.1f%n", media2Bimestre);
        System.out.println("-----------------------------------------------");
        System.out.printf("  Média do 1º Semestre: %.1f%n", media1Semestre);


        System.out.println("-----------------------------------------------");

        // 2º Semestre
        System.out.println("--- 2º SEMESTRE ---");
        // CONTINUAÇÃO DA EXIBIÇÃO: 3º Bimestre
        System.out.printf("  3º Bimestre: %.1f%n", media3Bimestre);
        // CONTINUAÇÃO DA EXIBIÇÃO: 4º Bimestre
        System.out.printf("  4º Bimestre: %.1f%n", media4Bimestre);
        System.out.println("-----------------------------------------------");
        // CONTINUAÇÃO DA EXIBIÇÃO: Média do 2º Semestre
        System.out.printf("  Média do 2º Semestre: %.1f%n", media2Semestre);

        System.out.println("-----------------------------------------------");

        // Média Final
        System.out.printf("  Média Final Anual: %.1f%n", mediaFinal);
        System.out.println("===============================================");

        // 8. Fechamento do Scanner
        scanner.close();
    }
}
