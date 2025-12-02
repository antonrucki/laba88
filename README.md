# laba88
#include <iostream>
#include <string>
#include <vector>
#include <memory>
#include <map>
#include <set>
#include <limits>
#include <ctime>
#include <iomanip>
#include <sstream>
#include <locale>

using namespace std;

// Предварительное объявление всех классов
class Subject;
class Question;
class Test;
class TestResult;
class User;
class Tutor;
class Student;

// Глобальные переменные для хранения данных
vector<shared_ptr<User>> allUsers;
vector<shared_ptr<Subject>> allSubjects;
vector<shared_ptr<Test>> allTests;

// ==============================================
// Класс: Subject (Предмет)
// ==============================================
class Subject {
private:
    int subjectId;
    string subjectName;
    string description;

public:
    Subject(int id, string name, string desc)
        : subjectId(id), subjectName(name), description(desc) {
    }

    string GetSubjectInfo() {
        return "Предмет: " + subjectName + "\nОписание: " + description;
    }

    string GetSubjectName() { return subjectName; }
    int GetSubjectId() { return subjectId; }
    string GetDescription() { return description; }
};

// ==============================================
// Класс: AnswerOption (Вариант ответа)
// ==============================================
class AnswerOption {
private:
    int optionId;
    string optionText;
    bool isCorrect;

public:
    AnswerOption(int id, string text, bool correct)
        : optionId(id), optionText(text), isCorrect(correct) {
    }

    string GetOptionText() { return optionText; }
    bool IsCorrect() { return isCorrect; }
    int GetOptionId() { return optionId; }
};

// ==============================================
// Класс: Question (Вопрос)
// ==============================================
class Question {
private:
    int questionId;
    string questionText;
    string questionType;
    int points;
    vector<AnswerOption> answerOptions;

public:
    Question(int id, string text, string type, int pts)
        : questionId(id), questionText(text), questionType(type), points(pts) {
    }

    void AddAnswerOption(const AnswerOption& option) {
        answerOptions.push_back(option);
    }

    bool CheckAnswer(const set<int>& selectedOptions) {
        set<int> correctOptions;
        for (size_t i = 0; i < answerOptions.size(); ++i) {
            if (answerOptions[i].IsCorrect()) {
                correctOptions.insert(static_cast<int>(i + 1));
            }
        }
        return selectedOptions == correctOptions;
    }

    string GetQuestionText() { return questionText; }
    string GetQuestionType() { return questionType; }
    int GetPoints() { return points; }
    vector<AnswerOption> GetAnswerOptions() { return answerOptions; }
    int GetQuestionId() { return questionId; }
};

// ==============================================
// Класс: TestResult (Результат теста)
// ==============================================
class TestResult {
private:
    int resultId;
    shared_ptr<Test> test;
    string completionDate;
    int score;
    int timeSpent;

public:
    TestResult(int id, shared_ptr<Test> t, string date, int scr, int time)
        : resultId(id), test(t), completionDate(date), score(scr), timeSpent(time) {
    }

    double CalculatePercentage(int maxScore) {
        return maxScore > 0 ? (static_cast<double>(score) / maxScore) * 100.0 : 0.0;
    }

    string GetResultDetails() {
        return "Результат #" + to_string(resultId) +
               "\nДата: " + completionDate +
               "\nБаллы: " + to_string(score) +
               "\nВремя: " + to_string(timeSpent) + " сек";
    }

    int GetScore() { return score; }
    shared_ptr<Test> GetTest() { return test; }
};

// ==============================================
// Класс: Test (Тест)
// ==============================================
class Test {
private:
    int testId;
    string testName;
    int timeLimit;
    int maxScore;
    bool isActive;
    vector<shared_ptr<Question>> questions;
    shared_ptr<Subject> subject;

public:
    Test(int id, string name, shared_ptr<Subject> subj)
        : testId(id), testName(name), subject(subj), isActive(true), maxScore(0), timeLimit(3600) {
    }

    void AddQuestion(shared_ptr<Question> question) {
        questions.push_back(question);
    }

    int CalculateMaxScore() {
        int totalScore = 0;
        for (const auto& question : questions) {
            totalScore += question->GetPoints();
        }
        maxScore = totalScore;
        return totalScore;
    }

    string GetTestInfo() {
        return "Тест: " + testName +
               "\nПредмет: " + subject->GetSubjectName() +
               "\nВопросов: " + to_string(questions.size()) +
               "\nМакс. балл: " + to_string(CalculateMaxScore());
    }

    int TakeTest() {
        cout << "\n=== Начало теста: " << testName << " ===" << endl;
        int score = 0;

        for (const auto& question : questions) {
            cout << "\nВопрос: " << question->GetQuestionText() << endl;
            cout << "Тип: " << (question->GetQuestionType() == "single" ? "один вариант" : "несколько вариантов") << endl;
            cout << "Баллы: " << question->GetPoints() << endl;

            // Показ вариантов ответа
            auto options = question->GetAnswerOptions();
            for (size_t i = 0; i < options.size(); ++i) {
                cout << i + 1 << ". " << options[i].GetOptionText() << endl;
            }

            // Ввод ответа пользователя
            set<int> selectedOptions;
            if (question->GetQuestionType() == "single") {
                cout << "Выберите один вариант (введите номер): ";
                int choice;
                while (!(cin >> choice) || choice < 1 || choice > static_cast<int>(options.size())) {
                    cout << "Неверный ввод. Выберите от 1 до " << options.size() << ": ";
                    cin.clear();
                    cin.ignore(numeric_limits<streamsize>::max(), '\n');
                }
                selectedOptions.insert(choice);
            }
            else {
                cout << "Выберите несколько вариантов (через пробел, завершите 0): ";
                int choice;
                while (cin >> choice && choice != 0) {
                    if (choice >= 1 && choice <= static_cast<int>(options.size())) {
                        selectedOptions.insert(choice);
                    }
                    else {
                        cout << "Неверный вариант. Пропускаем." << endl;
                    }
                }
                cin.clear();
                cin.ignore(numeric_limits<streamsize>::max(), '\n');
            }

            // Проверка ответа
            if (question->CheckAnswer(selectedOptions)) {
                score += question->GetPoints();
                cout << "✓ Ответ верный! +" << question->GetPoints() << " баллов" << endl;
            }
            else {
                cout << "✗ Ответ неверный" << endl;
            }
        }

        return score;
    }

    string GetTestName() { return testName; }
    int GetTestId() { return testId; }
    shared_ptr<Subject> GetSubject() { return subject; }
    bool IsActive() { return isActive; }
};

// ==============================================
// Класс: User (Базовый класс пользователя)
// ==============================================
class User {
protected:
    int userId;
    string firstName;
    string lastName;
    string email;
    string password;

public:
    User(int id, string first, string last, string mail, string pwd)
        : userId(id), firstName(first), lastName(last), email(mail), password(pwd) {
    }

    virtual string GetRole() = 0;
    virtual void ShowMenu() = 0;

    string GetFullName() {
        return firstName + " " + lastName;
    }

    string GetEmail() { return email; }
    string GetPassword() { return password; }
    int GetUserId() { return userId; }

    virtual ~User() {}
};

// ==============================================
// Класс: Tutor (Тьютор)
// ==============================================
class Tutor : public User {
private:
    string specialization;

public:
    Tutor(int id, string first, string last, string mail, string pwd, string spec)
        : User(id, first, last, mail, pwd), specialization(spec) {
    }

    string GetRole() override { return "Tutor"; }

    void ShowMenu() override {
        int choice;
        do {
            cout << "\n=== МЕНЮ ТЬЮТОРА ===" << endl;
            cout << "1. Создать новый тест" << endl;
            cout << "2. Добавить вопрос в тест" << endl;
            cout << "3. Просмотреть все тесты" << endl;
            cout << "4. Выйти" << endl;
            cout << "Выберите действие: ";

            if (!(cin >> choice)) {
                cout << "Ошибка ввода! Пожалуйста, введите число." << endl;
                cin.clear();
                cin.ignore(numeric_limits<streamsize>::max(), '\n');
                continue;
            }

            cin.ignore();

            switch (choice) {
            case 1:
                CreateTest();
                break;
            case 2:
                AddQuestionToExistingTest();
                break;
            case 3:
                ViewAllTests();
                break;
            case 4:
                cout << "Выход из меню тьютора..." << endl;
                break;
            default:
                cout << "Неверный выбор!" << endl;
            }
        } while (choice != 4);
    }

    void CreateTest() {
        cout << "\n--- Создание нового теста ---" << endl;

        if (allSubjects.empty()) {
            cout << "Сначала создайте предмет!" << endl;
            return;
        }

        int testId;
        string testName;

        cout << "ID теста: ";
        cin >> testId;
        cin.ignore();

        cout << "Название теста: ";
        getline(cin, testName);

        // Выбор предмета
        cout << "\nВыберите предмет:" << endl;
        for (size_t i = 0; i < allSubjects.size(); i++) {
            cout << i + 1 << ". " << allSubjects[i]->GetSubjectName() << endl;
        }

        int subjectChoice;
        cout << "Ваш выбор: ";
        cin >> subjectChoice;

        if (subjectChoice < 1 || subjectChoice > static_cast<int>(allSubjects.size())) {
            cout << "Неверный выбор предмета!" << endl;
            return;
        }

        auto subject = allSubjects[subjectChoice - 1];
        auto test = make_shared<Test>(testId, testName, subject);

        // Добавление вопросов
        int questionCount;
        cout << "Сколько вопросов будет в тесте? ";
        cin >> questionCount;
        cin.ignore();

        for (int i = 0; i < questionCount; i++) {
            cout << "\n--- Вопрос " << i + 1 << " ---" << endl;
            AddQuestionToTest(test);
        }

        test->CalculateMaxScore();
        allTests.push_back(test);
        cout << "Тест '" << testName << "' создан успешно!" << endl;
    }

    void AddQuestionToExistingTest() {
        if (allTests.empty()) {
            cout << "Нет доступных тестов." << endl;
            return;
        }

        cout << "\nВыберите тест:" << endl;
        for (size_t i = 0; i < allTests.size(); i++) {
            cout << i + 1 << ". " << allTests[i]->GetTestName() << endl;
        }

        int testChoice;
        cout << "Ваш выбор: ";
        cin >> testChoice;

        if (testChoice < 1 || testChoice > static_cast<int>(allTests.size())) {
            cout << "Неверный выбор!" << endl;
            return;
        }

        auto test = allTests[testChoice - 1];
        AddQuestionToTest(test);
        test->CalculateMaxScore();
        cout << "Вопрос добавлен в тест '" << test->GetTestName() << "'" << endl;
    }

    void AddQuestionToTest(shared_ptr<Test> test) {
        int qId, points, optionCount;
        string qText, qType;

        cout << "ID вопроса: ";
        cin >> qId;
        cin.ignore();
        cout << "Текст вопроса: ";
        getline(cin, qText);
        cout << "Тип вопроса (single/multiple): ";
        getline(cin, qType);
        cout << "Баллы за вопрос: ";
        cin >> points;
        cout << "Количество вариантов ответа: ";
        cin >> optionCount;
        cin.ignore();

        auto question = make_shared<Question>(qId, qText, qType, points);

        for (int i = 0; i < optionCount; i++) {
            string optionText;
            char isCorrect;

            cout << "Вариант " << i + 1 << ": ";
            getline(cin, optionText);
            cout << "Это правильный ответ? (y/n): ";
            cin >> isCorrect;
            cin.ignore();

            bool correct = (isCorrect == 'y' || isCorrect == 'Y');
            AnswerOption option(i + 1, optionText, correct);
            question->AddAnswerOption(option);
        }

        test->AddQuestion(question);
    }

    void ViewAllTests() {
        cout << "\n--- Все тесты ---" << endl;
        if (allTests.empty()) {
            cout << "Тестов пока нет." << endl;
            return;
        }

        for (size_t i = 0; i < allTests.size(); i++) {
            cout << i + 1 << ". " << allTests[i]->GetTestInfo() << "\n" << endl;
        }
    }

    string GetSpecialization() { return specialization; }
};

// ==============================================
// Класс: Student (Студент)
// ==============================================
class Student : public User {
private:
    string groupNumber;
    int enrollmentYear;
    map<int, shared_ptr<TestResult>> testResults;

public:
    Student(int id, string first, string last, string mail, string pwd, string group, int year)
        : User(id, first, last, mail, pwd), groupNumber(group), enrollmentYear(year) {
    }

    string GetRole() override { return "Student"; }

    void ShowMenu() override {
        int choice;
        do {
            cout << "\n=== МЕНЮ СТУДЕНТА ===" << endl;
            cout << "1. Просмотреть доступные тесты" << endl;
            cout << "2. Пройти тест" << endl;
            cout << "3. Просмотреть результаты" << endl;
            cout << "4. Выйти" << endl;
            cout << "Выберите действие: ";

            if (!(cin >> choice)) {
                cout << "Ошибка ввода! Пожалуйста, введите число." << endl;
                cin.clear();
                cin.ignore(numeric_limits<streamsize>::max(), '\n');
                continue;
            }

            cin.ignore();

            switch (choice) {
            case 1:
                ViewAvailableTests();
                break;
            case 2:
                TakeTest();
                break;
            case 3:
                ViewTestResults();
                break;
            case 4:
                cout << "Выход из меню студента..." << endl;
                break;
            default:
                cout << "Неверный выбор!" << endl;
            }
        } while (choice != 4);
    }

    void ViewAvailableTests() {
        cout << "\n--- Доступные тесты ---" << endl;
        if (allTests.empty()) {
            cout << "Нет доступных тестов." << endl;
            return;
        }

        for (size_t i = 0; i < allTests.size(); i++) {
            cout << i + 1 << ". " << allTests[i]->GetTestInfo() << "\n" << endl;
        }
    }

    void TakeTest() {
        if (allTests.empty()) {
            cout << "Нет доступных тестов." << endl;
            return;
        }

        ViewAvailableTests();

        int testChoice;
        cout << "Выберите тест для прохождения: ";

        if (!(cin >> testChoice)) {
            cout << "Ошибка ввода!" << endl;
            cin.clear();
            cin.ignore(numeric_limits<streamsize>::max(), '\n');
            return;
        }

        if (testChoice < 1 || testChoice > static_cast<int>(allTests.size())) {
            cout << "Неверный выбор!" << endl;
            return;
        }

        auto test = allTests[testChoice - 1];
        
        // Засекаем время начала
        time_t startTime = time(nullptr);
        int score = test->TakeTest();
        time_t endTime = time(nullptr);
        int timeSpent = static_cast<int>(endTime - startTime);

        // Получаем текущую дату
        time_t now = time(nullptr);
        tm* localTime = localtime(&now);
        char dateBuffer[80];
        strftime(dateBuffer, sizeof(dateBuffer), "%Y-%m-%d %H:%M:%S", localTime);
        string dateStr(dateBuffer);

        // Сохранение результата
        auto result = make_shared<TestResult>(
            static_cast<int>(testResults.size()) + 1,
            test,
            dateStr,
            score,
            timeSpent
        );
        testResults[test->GetTestId()] = result;

        int maxScore = test->CalculateMaxScore();
        double percentage = result->CalculatePercentage(maxScore);

        cout << "\n=== ТЕСТ ЗАВЕРШЕН ===" << endl;
        cout << "Ваш результат: " << score << " баллов" << endl;
        cout << "Максимальный балл: " << maxScore << endl;
        cout << "Процент выполнения: " << fixed << setprecision(1) << percentage << "%" << endl;
        cout << "Затраченное время: " << timeSpent << " секунд" << endl;
    }

    void ViewTestResults() {
        cout << "\n--- Ваши результаты ---" << endl;
        if (testResults.empty()) {
            cout << "У вас пока нет результатов." << endl;
            return;
        }

        for (const auto& pair : testResults) {
            auto result = pair.second;
            int maxScore = result->GetTest()->CalculateMaxScore();
            
            cout << result->GetResultDetails() << endl;
            cout << "Макс. балл: " << maxScore << endl;
            cout << "Процент: " << fixed << setprecision(1)
                 << result->CalculatePercentage(maxScore) << "%" << endl;
            cout << "------------------------" << endl;
        }
    }

    string GetGroup() { return groupNumber; }
    int GetEnrollmentYear() { return enrollmentYear; }
};

// ==============================================
// Функция аутентификации
// ==============================================
shared_ptr<User> Authenticate() {
    string email, password;

    cout << "\n=== СИСТЕМА ТЕСТИРОВАНИЯ ===" << endl;
    cout << "Логин (email): ";
    getline(cin, email);
    cout << "Пароль: ";
    getline(cin, password);

    for (const auto& user : allUsers) {
        if (user->GetEmail() == email && user->GetPassword() == password) {
            cout << "\nДобро пожаловать, " << user->GetFullName() << "!" << endl;
            cout << "Роль: " << user->GetRole() << endl;
            return user;
        }
    }

    cout << "Неверный логин или пароль!" << endl;
    return nullptr;
}

// ==============================================
// Инициализация тестовых данных
// ==============================================
void InitializeTestData() {
    // Создание тестовых предметов
    allSubjects.push_back(make_shared<Subject>(1, "C++ Programming", "Основы программирования на C++"));
    allSubjects.push_back(make_shared<Subject>(2, "Математика", "Высшая математика"));
    allSubjects.push_back(make_shared<Subject>(3, "Алгоритмы", "Структуры данных и алгоритмы"));

    // Создание тестовых пользователей
    allUsers.push_back(make_shared<Tutor>(1, "Иван", "Петров", "tutor@mail.com", "123", "Программирование"));
    allUsers.push_back(make_shared<Student>(1, "Мария", "Иванова", "student@mail.com", "123", "20-ИТ", 2020));
    allUsers.push_back(make_shared<Student>(2, "Алексей", "Сидоров", "student2@mail.com", "123", "21-ИТ", 2021));

    // Создание тестового теста 1
    auto subject1 = allSubjects[0];
    auto test1 = make_shared<Test>(1, "Основы C++", subject1);

    auto q1 = make_shared<Question>(1, "Что такое класс в C++?", "single", 5);
    q1->AddAnswerOption(AnswerOption(1, "Функция", false));
    q1->AddAnswerOption(AnswerOption(2, "Тип данных", true));
    q1->AddAnswerOption(AnswerOption(3, "Переменная", false));

    auto q2 = make_shared<Question>(2, "Какие модификаторы доступа есть в C++?", "multiple", 10);
    q2->AddAnswerOption(AnswerOption(1, "public", true));
    q2->AddAnswerOption(AnswerOption(2, "private", true));
    q2->AddAnswerOption(AnswerOption(3, "protected", true));
    q2->AddAnswerOption(AnswerOption(4, "internal", false));

    test1->AddQuestion(q1);
    test1->AddQuestion(q2);
    test1->CalculateMaxScore();
    allTests.push_back(test1);

    // Создание тестового теста 2
    auto subject2 = allSubjects[1];
    auto test2 = make_shared<Test>(2, "Математический тест", subject2);

    auto q3 = make_shared<Question>(3, "2 + 2 * 2 = ?", "single", 5);
    q3->AddAnswerOption(AnswerOption(1, "6", true));
    q3->AddAnswerOption(AnswerOption(2, "8", false));
    q3->AddAnswerOption(AnswerOption(3, "4", false));

    test2->AddQuestion(q3);
    test2->CalculateMaxScore();
    allTests.push_back(test2);
}

// ==============================================
// Основная функция
// ==============================================
int main() {
    setlocale(LC_ALL, "Russian");

    // Инициализация тестовых данных
    InitializeTestData();

    cout << "=== СИСТЕМА ТЕСТИРОВАНИЯ СТУДЕНТОВ ===" << endl;
    cout << "Тестовые данные загружены..." << endl;

    bool continueProgram = true;

    while (continueProgram) {
        cout << "\nДля авторизации введите любые символы (или Enter для выхода): ";
        string input;
        getline(cin, input);
        
        if (input.empty()) {
            cout << "Выход из программы..." << endl;
            break;
        }

        auto user = Authenticate();
        if (user != nullptr) {
            user->ShowMenu();
        }

        char choice;
        cout << "\nПродолжить работу с системой? (y/n): ";
        cin >> choice;
        cin.ignore();

        if (choice != 'y' && choice != 'Y') {
            continueProgram = false;
            cout << "Завершение работы программы..." << endl;
        }
    }

    cout << "Спасибо за использование системы тестирования!" << endl;
    return 0;
}
