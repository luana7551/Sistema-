import java.util.Scanner;

public class SistemaEscolarETemperatura {
    
    public static void main(String[] args) {
        Scanner input = new Scanner(System.in);
        int opcao;

        do {
            System.out.println("\n========= MENU =========");
            System.out.println("1 - Calcular médias escolares (Atividade 01)");
            System.out.println("2 - Converter temperatura (Atividade 02)");
            System.out.println("0 - Sair");
            System.out.print("Escolha uma opção: ");
            opcao = input.nextInt();

            switch (opcao) {
                case 1:
                    calcularMediasEscolares(input);
                    break;

                case 2:
                    converterTemperatura(input);
                    break;

                case 0:
                    System.out.println("Encerrando o programa...");
                    break;

                default:
                    System.out.println("Opção inválida! Tente novamente.");
            }

        } while (opcao != 0);
    }

    // ============================================
    //        ATIVIDADE 01 - MÉDIAS ESCOLARES
    // ============================================
    public static void calcularMediasEscolares(Scanner input) {
        double[] notas = new double[8];

        System.out.println("\nDigite as 8 notas do aluno:");
        for (int i = 0; i < notas.length; i++) {
            System.out.print("Nota " + (i + 1) + ": ");
            notas[i] = input.nextDouble();
        }

        // Médias bimestrais
        double b1 = (notas[0] + notas[1]) / 2;
        double b2 = (notas[2] + notas[3]) / 2;
        double b3 = (notas[4] + notas[5]) / 2;
        double b4 = (notas[6] + notas[7]) / 2;

        // Médias semestrais
        double s1 = (b1 + b2) / 2;
        double s2 = (b3 + b4) / 2;

        // Média final
        double mediaFinal = (s1 + s2) / 2;

        System.out.println("\n===== RESULTADOS =====");
        System.out.printf("1º Bimestre: %.1f%n", b1);
        System.out.printf("2º Bimestre: %.1f%n", b2);
        System.out.printf("1º Semestre: %.1f%n", s1);
        System.out.println("----------------------");
        System.out.printf("3º Bimestre: %.1f%n", b3);
        System.out.printf("4º Bimestre: %.1f%n", b4);
        System.out.printf("2º Semestre: %.1f%n", s2);
        System.out.printf("\nMédia Final: %.1f%n", mediaFinal);
    }

    // ============================================
    //      ATIVIDADE 02 - CONVERSOR TEMPERATURA
    // ============================================
    public static void converterTemperatura(Scanner input) {
        System.out.print("\nDigite a temperatura em Celsius (°C): ");
        double celsius = input.nextDouble();

        double fahrenheit = (celsius * 9 / 5) + 32;
        double kelvin = celsius + 273.15;

        System.out.println("\n===== CONVERSÃO =====");
        System.out.printf("Temperatura em Celsius: %.2f °C%n", celsius);
        System.out.printf("Temperatura em Fahrenheit: %.1f °F%n", fahrenheit);
        System.out.printf("Temperatura em Kelvin: %.2f K%n", kelvin);
    }
}
