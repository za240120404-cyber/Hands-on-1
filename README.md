public class Main {
    public static void main(String[] args) {
        // Data Set
        double[] x = {1, 2, 3, 4, 5};
        double[] y = {2, 4, 6, 8, 10};
        int n = x.length;

        double sumX = 0, sumY = 0, sumXY = 0, sumX2 = 0;

        for (int i = 0; i < n; i++) {
            sumX += x[i];
            sumY += y[i];
            sumXY += x[i] * y[i];
            sumX2 += x[i] * x[i];
        }

        // Cálculo de Beta 1 (Pendiente)
        double beta1 = (n * sumXY - sumX * sumY) / (n * sumX2 - sumX * sumX);

        // Cálculo de Beta 0 (Intersección)
        double beta0 = (sumY - beta1 * sumX) / n;

        // Resultados
        System.out.println("Resultados de la Regresión Lineal:");
        System.out.println("---------------------------------");
        System.out.printf("Beta 0 (Intersección): %.2f%n", beta0);
        System.out.printf("Beta 1 (Pendiente): %.2f%n", beta1);
        System.out.println("Ecuación: y = " + beta0 + " + " + beta1 + "x");
    }
}
