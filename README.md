import java.awt.*;
import java.math.BigDecimal;
import java.math.RoundingMode;
import java.util.HashMap;
import java.util.Map;
import javax.swing.*;

public class CurrencyConverter extends JFrame {

    private static final long serialVersionUID = 1L;

    private JComboBox<String> fromCombo;
    private JComboBox<String> toCombo;
    private JTextField amountField;
    private JButton convertButton;
    private JLabel resultLabel;

    // Exchange rates based on USD
    // 1 USD = given amount of currency
    private static final Map<String, BigDecimal> rates = new HashMap<>();

    static {
        rates.put("USD", new BigDecimal("1.0000"));
        rates.put("INR", new BigDecimal("83.5000"));
        rates.put("EUR", new BigDecimal("0.9200"));
        rates.put("GBP", new BigDecimal("0.7900"));
        rates.put("JPY", new BigDecimal("157.2000"));
        rates.put("AUD", new BigDecimal("1.5700"));
        rates.put("CAD", new BigDecimal("1.3600"));
        rates.put("SGD", new BigDecimal("1.3600"));
        rates.put("CNY", new BigDecimal("7.2000"));
        rates.put("KRW", new BigDecimal("1410.0000"));
    }

    public CurrencyConverter() {

        setTitle("Currency Converter");
        setSize(450, 350);
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setLocationRelativeTo(null);

        String[] currencies = rates.keySet().toArray(new String[0]);

        fromCombo = new JComboBox<>(currencies);
        toCombo = new JComboBox<>(currencies);

        amountField = new JTextField("1.00", 15);

        convertButton = new JButton("Convert");

        resultLabel = new JLabel("Result: ");

        JPanel panel = new JPanel(new GridBagLayout());

        GridBagConstraints gbc = new GridBagConstraints();

        gbc.insets = new Insets(10, 10, 10, 10);
        gbc.fill = GridBagConstraints.HORIZONTAL;

        // Amount
        gbc.gridx = 0;
        gbc.gridy = 0;

        panel.add(new JLabel("Amount:"), gbc);

        gbc.gridx = 1;

        panel.add(amountField, gbc);

        // From
        gbc.gridx = 0;
        gbc.gridy = 1;

        panel.add(new JLabel("From:"), gbc);

        gbc.gridx = 1;

        panel.add(fromCombo, gbc);

        // To
        gbc.gridx = 0;
        gbc.gridy = 2;

        panel.add(new JLabel("To:"), gbc);

        gbc.gridx = 1;

        panel.add(toCombo, gbc);

        // Convert button
        gbc.gridx = 0;
        gbc.gridy = 3;
        gbc.gridwidth = 2;

        panel.add(convertButton, gbc);

        // Result
        gbc.gridy = 4;

        panel.add(resultLabel, gbc);

        add(panel);

        // Button click
        convertButton.addActionListener(e -> convertCurrency());

        // Press Enter in amount field
        amountField.addActionListener(e -> convertCurrency());
    }

    private void convertCurrency() {

        String from = (String) fromCombo.getSelectedItem();
        String to = (String) toCombo.getSelectedItem();

        String amountText = amountField.getText().trim();

        BigDecimal amount;

        try {

            amount = new BigDecimal(amountText);

            if (amount.compareTo(BigDecimal.ZERO) < 0) {

                throw new NumberFormatException();

            }

        } catch (NumberFormatException e) {

            JOptionPane.showMessageDialog(
                    this,
                    "Please enter a valid non-negative number.",
                    "Input Error",
                    JOptionPane.ERROR_MESSAGE
            );

            return;
        }

        try {

            BigDecimal result = convert(
                    amount,
                    from,
                    to
            );

            result = result.setScale(
                    4,
                    RoundingMode.HALF_UP
            );

            resultLabel.setText(
                    "Result: " +
                    result.toPlainString() +
                    " " +
                    to
            );

        } catch (Exception e) {

            JOptionPane.showMessageDialog(
                    this,
                    "Conversion error: " + e.getMessage(),
                    "Error",
                    JOptionPane.ERROR_MESSAGE
            );
        }
    }

    private BigDecimal convert(
            BigDecimal amount,
            String from,
            String to) {

        if (from.equals(to)) {

            return amount;
        }

        BigDecimal fromRate = rates.get(from);
        BigDecimal toRate = rates.get(to);

        if (fromRate == null || toRate == null) {

            throw new IllegalArgumentException(
                    "Currency rate not found."
            );
        }

        // Convert FROM currency to USD
        BigDecimal amountInUSD = amount.divide(
                fromRate,
                12,
                RoundingMode.HALF_UP
        );

        // Convert USD to TO currency
        return amountInUSD.multiply(toRate);
    }

    public static void main(String[] args) {

        SwingUtilities.invokeLater(() -> {

            CurrencyConverter app =
                    new CurrencyConverter();

            app.setVisible(true);
        });
    }
}
