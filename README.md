# -memory_card
Хотите проверить свой ум по литературе, вам будут предоставлены вопросы и 4 варианта ответа, после их завершения вам будет выводиться статистика вашего прохождения
from PyQt5. QtCore import Qt
from PyQt5. QtWidgets import (QApplication, QWidget, QHBoxLayout, QVBoxLayout, QGroupBox, QButtonGroup, QRadioButton, QPushButton, QLabel)
from random import shuffle
# функция, которая перемешивает элементы списка

class Question():
    '''содержит вопрос, правильный ответ и три неправильных'''
    def __init__(self, question, right_answer, wrong1, wrong2, wrong3):
        # все строки надо задать при создании объекта, они запоминаются в свойства
        self.question = question
        self.right_answer = right_answer
        self.wrong1 = wrong1
        self.wrong2 = wrong2
        self.wrong3 = wrong3

question_list = []
question_list.append(Question('В каком году родился Пушкин?', '1799', '1804', '1695', '1809'))
question_list.append(Question('В каком году умер Лермотнов?', '1841', '1814', '1854', '1826'))
question_list.append(Question('Сколько лет прожил Есенин?', '30', '28', '37', '25'))
question_list.append(Question('Сколько стихов за свою жизнь составил Пушкин?', '783', '695', '838', '739'))
question_list.append(Question('Кто автор произведения Капитанская дочка?', 'Пушкин', 'Толстой', 'Лермонтов', 'Тютчев'))
question_list.append(Question('Кто автор произведения Мцыри?', 'Лермонтов', 'Толстой', 'Есенин', 'Пушкин'))
question_list.append(Question('Кто автор стихотворения Детство?', 'Суриков', 'Толстой', 'Есенин', 'Пушкин'))
question_list.append(Question('Сколько глав в произведении Мцыри?', '26', '13', '47', '39'))
question_list.append(Question('Какая основная тема Есенина?', 'Родина', 'Одиночество', 'Дружба', 'Любовь'))
question_list.append(Question('Какое отчество у Сергея Есенина?', 'Александрович', 'Михайлович', 'Андреевич', 'Егорович'))

app = QApplication([])

window = QWidget()
window.setWindowTitle('Memo Cart')

'''Интерфейс приложения Memory Card'''
btn_OK = QPushButton('Ответить')
lb_Question = QLabel('В каком году была основана Москва?')

RadioGroupBox = QGroupBox("Варианты ответов")
rbtn_1 = QRadioButton('1147')
rbtn_2 = QRadioButton('1242')
rbtn_3 = QRadioButton('1861')
rbtn_4 = QRadioButton('1943')

RadioGroup = QButtonGroup()
RadioGroup.addButton(rbtn_1)
RadioGroup.addButton(rbtn_2)
RadioGroup.addButton(rbtn_3)
RadioGroup.addButton(rbtn_4)

layout_ans1 = QVBoxLayout()
layout_ans2 = QHBoxLayout()
layout_ans3 = QHBoxLayout()
layout_ans2.addWidget(rbtn_1)
layout_ans2.addWidget(rbtn_2)
layout_ans3.addWidget(rbtn_3)
layout_ans3.addWidget(rbtn_4)

layout_ans1.addLayout(layout_ans2)
layout_ans1.addLayout(layout_ans3)

RadioGroupBox.setLayout(layout_ans1)

#создание панели результата!!!
AnsGroupBox = QGroupBox("Результат теста")
lb_Result = QLabel('прав ты или нет')#здесь размещается надпись 'правильно' или 'неправильно'
lb_Correct = QLabel('ответ будет тут!!!')# здесь будет написан текст ответа

layout_res = QVBoxLayout()
layout_res.addWidget(lb_Result, alignment=(Qt.AlignLeft | Qt.AlignTop))# размещение надписи прав. или неправ.
layout_res.addWidget(lb_Correct, alignment=Qt.AlignHCenter, stretch=2)# размещение написания текста ответа
AnsGroupBox.setLayout(layout_res)

layout_line1 = QHBoxLayout()
layout_line2 = QHBoxLayout()
layout_line3 = QHBoxLayout()

layout_line1.addWidget(lb_Question, alignment=(Qt.AlignHCenter | Qt.AlignVCenter))
# размещаем на одной строке обе панели, одна из нихскрывается, другая показывается:
layout_line2.addWidget(RadioGroupBox)

layout_line2.addWidget(AnsGroupBox)
AnsGroupBox.hide()# скрываем первоначальную панель с вопросами

layout_line3.addStretch(1)
layout_line3.addWidget(btn_OK, stretch=2)
layout_line3.addStretch(1)

layout_card = QVBoxLayout()
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             
layout_card.addLayout(layout_line1, stretch=2)
layout_card.addLayout(layout_line2, stretch=8)
layout_card.addStretch(1)
layout_card.addLayout(layout_line3, stretch=1)
layout_card.addStretch(1)
layout_card.addSpacing(5)

window.setLayout(layout_card)

def show_result():
    '''показатель ответов'''
    RadioGroupBox.hide()
    AnsGroupBox.show()
    btn_OK.setText('Следующий вопрос')


def show_question():
    '''показатель панель вопросов'''
    RadioGroupBox.show()
    AnsGroupBox.hide()
    btn_OK.setText('Ответить')
    RadioGroup.setExclusive(False)
    rbtn_1.setChecked(False)
    rbtn_2.setChecked(False)
    rbtn_3.setChecked(False)
    rbtn_4.setChecked(False)
    RadioGroup.setExclusive(True)

answers = [rbtn_1, rbtn_2, rbtn_3, rbtn_4]

def ask(q: Question):
    '''функция записывает значение вопроса и ответов в соответствующие ыиджеты,
    при этом варианты ответов распределяются случайным образом'''
    shuffle(answers)#перемешали список из новок, теперь на первом месте списка какая-то переменная
    answers[0].setText(q.right_answer)# первый элемент списка - правильный ответ
    answers[1].setText(q.wrong1)#неправильный ответ
    answers[2].setText(q.wrong2)#неправильный ответ
    answers[3].setText(q.wrong3)#неправильный ответ
    lb_Question.setText(q.question)# вопрос
    lb_Correct.setText(q.right_answer)# ответ
    show_question()# показываем панель вопросов

def show_correct(res):
    """показать результат - установить переданный текст в надпись "результат" и покажем нужную панель"""
    lb_Result.setText(res)
    show_result()

def  check_answer():
    """если выбран какой-то вариант ответа, то надо проверить и показать панель ответов"""
    if answers[0].isChecked():
        # правильный ответ!
        show_correct('Правильно!')
        window.score += 1
        print('Статистика\n- Всего вопросов:', window.total,'\n-Правильных ответов:', window.score)
        print('Рейтинг:', (window.score/window.total*100), '%')
    else:
        if answers[1].isChecked() or answers[2].isChecked() or answers[3].isChecked():
            # неправильный ответ!
            show_correct('Неверно!')
            print('Рейтинг:', (window.score/window.total*100), '%')

def next_question():
    ''' задаём следующий вопрос из списка '''
    window.total += 1
    print('Статистика\n- Всего вопросов:', window.total,'\n-Правильных ответов:', window.score)# \ - переносит на следующую строчку!

    window.cur_question = window.cur_question + 1 # переходим к следующему вопросу
    if window.cur_question >= len(question_list):
        window.cur_question = 0 # если список вопросов закончимлся - идём сначала
    q = question_list[window.cur_question] # взяли вопрос
    ask(q) # спросили

def click_OK():
    if btn_OK.text() == 'Ответить':
        check_answer() #проверка ответа
    else:
        next_question() # следующий вопрос

#текущий вопрос из списка делаем свойством оюбъекта окно
window.cur_question = -1
btn_OK.clicked.connect(click_OK) # по нажатии на кнопку, что конкретно происходит

window.score = 0
window.total = 0

next_question()

btn_OK.setStyleSheet('background-color: black; color: red; font_size: 16px')
lb_Question.setStyleSheet('color: #022864; font_size: 13px')
lb_Result.setStyleSheet('color: #8b270e; font_size: 15px')
RadioGroupBox.setStyleSheet('color: #270352; font_size: 10px')
lb_Correct.setStyleSheet('color: #01651a; font_size: 15px')

window.show()
app.exec()
