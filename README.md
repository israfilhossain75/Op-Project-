package quizgame;

import javax.swing.*;
import javax.swing.border.EmptyBorder;
import java.awt.*;
import java.util.ArrayList;
import java.util.Collections;

public class QuizGame extends JFrame {

    private final Color BG = new Color(17, 24, 39);
    private final Color PANEL = new Color(31, 41, 55);
    private final Color OPTION = new Color(71, 85, 105);
    private final Color PURPLE = new Color(99, 102, 241);
    private final Color WHITE = Color.WHITE;

    private CardLayout cardLayout;
    private JPanel mainPanel;

    private JTextField nameField;
    private JComboBox<String> categoryBox;

    private JLabel questionLabel;
    private JLabel timerLabel;
    private JLabel progressLabel;
    private JLabel feedbackLabel;

    private JButton[] optionButtons = new JButton[4];
    private JButton nextButton;

    private ArrayList<Question> questions =
            new ArrayList<>();

    private int currentQuestion = 0;
    private int score = 0;
    private int timeLeft = 15;

    private String playerName;
    private String selectedCategory;

    private Timer timer;

    // Constructor
    public QuizGame() {

        setTitle("Quiz Game");
        setSize(850, 600);
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setLocationRelativeTo(null);
        setResizable(false);

        cardLayout = new CardLayout();
        mainPanel = new JPanel(cardLayout);

        mainPanel.add(createWelcomePanel(), "welcome");
        mainPanel.add(createQuizPanel(), "quiz");

        add(mainPanel);

        cardLayout.show(mainPanel, "welcome");
    }

    // Welcome Screen
    private JPanel createWelcomePanel() {

        JPanel root = new JPanel(null);
        root.setBackground(BG);

        JPanel card = new JPanel(null);
        card.setBounds(160, 55, 500, 440);
        card.setBackground(PANEL);

        JLabel title = new JLabel("QUIZ GAME");
        title.setBounds(50, 35, 400, 50);
        title.setFont(new Font("Arial", Font.BOLD, 34));
        title.setForeground(WHITE);
        title.setHorizontalAlignment(JLabel.CENTER);
        card.add(title);

        JLabel subtitle = new JLabel(
                "Challenge Your Knowledge!"
        );

        subtitle.setBounds(50, 85, 400, 30);
        subtitle.setFont(new Font("Arial", Font.PLAIN, 16));
        subtitle.setForeground(new Color(156, 163, 175));
        subtitle.setHorizontalAlignment(JLabel.CENTER);
        card.add(subtitle);

        JLabel nameLabel = new JLabel("Enter Your Name");
        nameLabel.setBounds(55, 145, 350, 25);
        nameLabel.setFont(new Font("Arial", Font.BOLD, 15));
        nameLabel.setForeground(WHITE);
        card.add(nameLabel);

        nameField = new JTextField();
        nameField.setBounds(55, 175, 390, 42);
        nameField.setFont(new Font("Arial", Font.PLAIN, 16));
        nameField.setForeground(WHITE);
        nameField.setBackground(OPTION);
        nameField.setCaretColor(WHITE);
        nameField.setBorder(
                new EmptyBorder(5, 12, 5, 12)
        );
        card.add(nameField);

        JLabel categoryLabel = new JLabel(
                "Select Category"
        );

        categoryLabel.setBounds(55, 235, 350, 25);
        categoryLabel.setFont(
                new Font("Arial", Font.BOLD, 15)
        );
        categoryLabel.setForeground(WHITE);
        card.add(categoryLabel);

        String[] categories = {
            "General Knowledge",
            "Science",
            "Programming"
        };

        categoryBox = new JComboBox<>(categories);
        categoryBox.setBounds(55, 265, 390, 42);
        categoryBox.setFont(
                new Font("Arial", Font.PLAIN, 15)
        );
        categoryBox.setForeground(WHITE);
        categoryBox.setBackground(OPTION);
        categoryBox.setFocusable(false);

        categoryBox.setRenderer(
            new DefaultListCellRenderer() {

                @Override
                public Component getListCellRendererComponent(
                        JList<?> list,
                        Object value,
                        int index,
                        boolean selected,
                        boolean focused) {

                    JLabel label = (JLabel)
                        super.getListCellRendererComponent(
                            list, value, index,
                            selected, focused
                        );

                    label.setOpaque(true);
                    label.setForeground(WHITE);

                    label.setBackground(
                        selected ? PURPLE : OPTION
                    );

                    label.setBorder(
                        new EmptyBorder(7, 10, 7, 10)
                    );

                    return label;
                }
            }
        );

        card.add(categoryBox);

        JButton startButton = createButton(
                "START QUIZ", PURPLE
        );

        startButton.setBounds(55, 340, 390, 48);

        startButton.addActionListener(e -> {

            playerName = nameField.getText().trim();

            if (playerName.isEmpty()) {

                JOptionPane.showMessageDialog(
                    this,
                    "Please enter your name!",
                    "Warning",
                    JOptionPane.WARNING_MESSAGE
                );

                return;
            }

            selectedCategory =
                    categoryBox.getSelectedItem().toString();

            loadQuestions();

            currentQuestion = 0;
            score = 0;

            cardLayout.show(mainPanel, "quiz");

            showQuestion();
        });

        card.add(startButton);

        root.add(card);

        return root;
    }

    // Quiz Screen
    private JPanel createQuizPanel() {

        JPanel root = new JPanel(null);
        root.setBackground(BG);

        progressLabel = new JLabel();
        progressLabel.setBounds(45, 25, 300, 30);
        progressLabel.setFont(
                new Font("Arial", Font.BOLD, 16)
        );
        progressLabel.setForeground(WHITE);
        root.add(progressLabel);

        timerLabel = new JLabel();
        timerLabel.setBounds(650, 25, 150, 30);
        timerLabel.setFont(
                new Font("Arial", Font.BOLD, 17)
        );
        timerLabel.setForeground(Color.YELLOW);
        timerLabel.setHorizontalAlignment(JLabel.RIGHT);
        root.add(timerLabel);

        JPanel questionPanel = new JPanel(null);
        questionPanel.setBounds(45, 85, 745, 120);
        questionPanel.setBackground(PANEL);

        questionLabel = new JLabel();
        questionLabel.setBounds(25, 15, 695, 90);
        questionLabel.setFont(
                new Font("Arial", Font.BOLD, 21)
        );
        questionLabel.setForeground(WHITE);

        questionPanel.add(questionLabel);
        root.add(questionPanel);

        feedbackLabel = new JLabel(
                "Select the correct answer."
        );

        feedbackLabel.setBounds(55, 215, 700, 25);
        feedbackLabel.setFont(
                new Font("Arial", Font.BOLD, 14)
        );
        feedbackLabel.setForeground(
                new Color(156, 163, 175)
        );

        root.add(feedbackLabel);

        for (int i = 0; i < 4; i++) {

            optionButtons[i] = createButton(
                    "", OPTION
            );

            optionButtons[i].setFont(
                    new Font("Arial", Font.BOLD, 15)
            );

            optionButtons[i].setBounds(
                    55 + (i % 2) * 365,
                    260 + (i / 2) * 85,
                    330, 60
            );

            final int selected = i;

            optionButtons[i].addActionListener(
                e -> checkAnswer(selected)
            );

            root.add(optionButtons[i]);
        }

        nextButton = createButton(
                "NEXT QUESTION", PURPLE
        );

        nextButton.setBounds(280, 470, 270, 45);
        nextButton.setEnabled(false);

        nextButton.addActionListener(e -> {

            currentQuestion++;

            if (currentQuestion < questions.size()) {

                showQuestion();

            } else {

                showResult();
            }
        });

        root.add(nextButton);

        return root;
    }

    // Create Button
    private JButton createButton(
            String text, Color background) {

        JButton button = new JButton(text);

        button.setFont(
                new Font("Arial", Font.BOLD, 15)
        );

        button.setForeground(WHITE);
        button.setBackground(background);
        button.setOpaque(true);
        button.setContentAreaFilled(true);
        button.setBorderPainted(false);
        button.setFocusPainted(false);

        button.setCursor(
                new Cursor(Cursor.HAND_CURSOR)
        );

        return button;
    }

    // Question Class
    private static class Question {

        String question;
        String[] options;
        int correctAnswer;

        Question(
                String question,
                String[] options,
                int correctAnswer) {

            this.question = question;
            this.options = options;
            this.correctAnswer = correctAnswer;
        }
    }

    // Load Questions
    private void loadQuestions() {

        questions.clear();

        if (selectedCategory.equals("Science")) {

            questions.add(new Question(
                "Which planet is known as the Red Planet?",
                new String[]{"Venus", "Mars", "Jupiter", "Mercury"}, 1
            ));

            questions.add(new Question(
                "What is the chemical formula of water?",
                new String[]{"CO2", "O2", "H2O", "NaCl"}, 2
            ));

            questions.add(new Question(
                "Which gas do plants absorb?",
                new String[]{"Oxygen", "Carbon dioxide", "Nitrogen", "Hydrogen"}, 1
            ));

            questions.add(new Question(
                "What is the center of an atom?",
                new String[]{"Nucleus", "Electron", "Shell", "Cell"}, 0
            ));

            questions.add(new Question(
                "Which organ pumps blood?",
                new String[]{"Lungs", "Brain", "Heart", "Liver"}, 2
            ));

            questions.add(new Question(
                "What is the nearest star to Earth?",
                new String[]{"Sirius", "Sun", "Polaris", "Vega"}, 1
            ));

            questions.add(new Question(
                "Which force pulls objects toward Earth?",
                new String[]{"Friction", "Gravity", "Magnetism", "Pressure"}, 1
            ));

            questions.add(new Question(
                "How many bones are in an adult human body?",
                new String[]{"106", "206", "306", "406"}, 1
            ));

            questions.add(new Question(
                "Which vitamin is produced with sunlight exposure?",
                new String[]{"Vitamin A", "Vitamin B", "Vitamin C", "Vitamin D"}, 3
            ));

            questions.add(new Question(
                "At sea level, water boils at?",
                new String[]{"50 C", "75 C", "100 C", "150 C"}, 2
            ));

        } else if (selectedCategory.equals("Programming")) {

            questions.add(new Question(
                "Which language is used in this project?",
                new String[]{"Python", "Java", "C", "PHP"}, 1
            ));

            questions.add(new Question(
                "What does CPU stand for?",
                new String[]{"Central Processing Unit", "Computer Personal Unit", "Control Program Unit", "Central Power Unit"}, 0
            ));

            questions.add(new Question(
                "Which data structure follows FIFO?",
                new String[]{"Stack", "Tree", "Queue", "Graph"}, 2
            ));

            questions.add(new Question(
                "Which symbol ends a C statement?",
                new String[]{".", ":", ";", ","}, 2
            ));

            questions.add(new Question(
                "What does HTML stand for?",
                new String[]{"HyperText Markup Language", "HighText Machine Language", "HyperTool Language", "Home Text Language"}, 0
            ));

            questions.add(new Question(
                "Which index starts a C array?",
                new String[]{"0", "1", "-1", "2"}, 0
            ));

            questions.add(new Question(
                "Which keyword creates an object in Java?",
                new String[]{"class", "new", "this", "void"}, 1
            ));

            questions.add(new Question(
                "Which is not a programming language?",
                new String[]{"Java", "Python", "C++", "HTTP"}, 3
            ));

            questions.add(new Question(
                "Which OOP concept bundles data and methods?",
                new String[]{"Inheritance", "Encapsulation", "Compilation", "Loop"}, 1
            ));

            questions.add(new Question(
                "Which loop executes at least once?",
                new String[]{"for", "while", "do-while", "if"}, 2
            ));

        } else {

            questions.add(new Question(
                "What is the capital of Bangladesh?",
                new String[]{"Dhaka", "Chittagong", "Khulna", "Rajshahi"}, 0
            ));

            questions.add(new Question(
                "Which is the largest ocean?",
                new String[]{"Atlantic", "Indian", "Arctic", "Pacific"}, 3
            ));

            questions.add(new Question(
                "How many days are in a leap year?",
                new String[]{"364", "365", "366", "367"}, 2
            ));

            questions.add(new Question(
                "Which country has the Eiffel Tower?",
                new String[]{"Italy", "France", "Spain", "Germany"}, 1
            ));

            questions.add(new Question(
                "What is the currency of Japan?",
                new String[]{"Won", "Yuan", "Yen", "Dollar"}, 2
            ));

            questions.add(new Question(
                "Which is the largest continent?",
                new String[]{"Africa", "Europe", "Asia", "Australia"}, 2
            ));

            questions.add(new Question(
                "Who wrote the national anthem of Bangladesh?",
                new String[]{"Kazi Nazrul Islam", "Jibanananda Das", "Rabindranath Tagore", "Sukanta"}, 2
            ));

            questions.add(new Question(
                "Which is the largest planet?",
                new String[]{"Earth", "Saturn", "Jupiter", "Neptune"}, 2
            ));

            questions.add(new Question(
                "What is the national flower of Bangladesh?",
                new String[]{"Rose", "Water Lily", "Sunflower", "Jasmine"}, 1
            ));

            questions.add(new Question(
                "How many letters are in the English alphabet?",
                new String[]{"24", "25", "26", "27"}, 2
            ));
        }

        Collections.shuffle(questions);
    }

    // Display Question
    private void showQuestion() {

        if (timer != null) {
            timer.stop();
        }

        Question q = questions.get(currentQuestion);

        progressLabel.setText(
                "QUESTION " + (currentQuestion + 1)
                + " / " + questions.size()
        );

        questionLabel.setText(
                "<html><body style='width:660px'>"
                + q.question + "</body></html>"
        );

        feedbackLabel.setText(
                "Select the correct answer."
        );

        feedbackLabel.setForeground(
                new Color(156, 163, 175)
        );

        for (int i = 0; i < 4; i++) {

            optionButtons[i].setText(
                    (char)('A' + i) + ". " + q.options[i]
            );

            optionButtons[i].setBackground(OPTION);
            optionButtons[i].setForeground(WHITE);
            optionButtons[i].setEnabled(true);
        }

        nextButton.setEnabled(false);

        startTimer();
    }

    // Check Answer
    private void checkAnswer(int selected) {

        if (timer != null) {
            timer.stop();
        }

        Question q = questions.get(currentQuestion);

        if (selected == q.correctAnswer) {

            score++;

            feedbackLabel.setText(
                    "Correct! Great job."
            );

            feedbackLabel.setForeground(
                    new Color(74, 222, 128)
            );

        } else {

            feedbackLabel.setText(
                    "Wrong answer! Try the next question."
            );

            feedbackLabel.setForeground(
                    new Color(248, 113, 113)
            );
        }

        optionButtons[q.correctAnswer].setBackground(
                new Color(21, 128, 61)
        );

        if (selected != q.correctAnswer) {

            optionButtons[selected].setBackground(
                    new Color(185, 28, 28)
            );
        }

        for (JButton button : optionButtons) {
            button.setEnabled(false);
        }

        nextButton.setEnabled(true);

        if (currentQuestion == questions.size() - 1) {
            nextButton.setText("VIEW RESULT");
        }
    }

    // Countdown Timer
    private void startTimer() {

        timeLeft = 15;

        timerLabel.setText("15 Seconds");
        timerLabel.setForeground(Color.YELLOW);

        timer = new Timer(1000, e -> {

            timeLeft--;

            timerLabel.setText(
                    timeLeft + " Seconds"
            );

            if (timeLeft <= 5) {
                timerLabel.setForeground(Color.RED);
            }

            if (timeLeft <= 0) {

                timer.stop();

                Question q = questions.get(currentQuestion);

                optionButtons[q.correctAnswer].setBackground(
                        new Color(21, 128, 61)
                );

                feedbackLabel.setText(
                        "Time is up!"
                );

                feedbackLabel.setForeground(Color.RED);

                for (JButton button : optionButtons) {
                    button.setEnabled(false);
                }

                nextButton.setEnabled(true);

                if (currentQuestion == questions.size() - 1) {
                    nextButton.setText("VIEW RESULT");
                }
            }
        });

        timer.start();
    }

    // Result Screen
    private JPanel createResultPanel() {

        JPanel root = new JPanel(null);
        root.setBackground(BG);

        JPanel card = new JPanel(null);
        card.setBounds(160, 65, 500, 420);
        card.setBackground(PANEL);

        JLabel title = new JLabel("QUIZ COMPLETED!");
        title.setBounds(40, 35, 420, 50);
        title.setFont(
                new Font("Arial", Font.BOLD, 28)
        );
        title.setForeground(WHITE);
        title.setHorizontalAlignment(JLabel.CENTER);
        card.add(title);

        JLabel name = new JLabel();
        name.setBounds(40, 100, 420, 30);
        name.setFont(
                new Font("Arial", Font.PLAIN, 18)
        );
        name.setForeground(Color.LIGHT_GRAY);
        name.setHorizontalAlignment(JLabel.CENTER);
        card.add(name);

        JLabel resultScore = new JLabel();
        resultScore.setBounds(40, 145, 420, 65);
        resultScore.setFont(
                new Font("Arial", Font.BOLD, 45)
        );
        resultScore.setForeground(
                new Color(74, 222, 128)
        );
        resultScore.setHorizontalAlignment(JLabel.CENTER);
        card.add(resultScore);

        JLabel percentage = new JLabel();
        percentage.setBounds(40, 215, 420, 35);
        percentage.setFont(
                new Font("Arial", Font.BOLD, 18)
        );
        percentage.setForeground(WHITE);
        percentag
