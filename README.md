# random-number
import random

class GuessGame:
    def __init__(self):
        self.score = 0
        self.games_played = 0
    
    def play_game(self, max_number=100, attempts=10):
        secret_number = random.randint(1, max_number)
        print(f"\nУгадай число от 1 до {max_number}!")
        
        for attempt in range(1, attempts + 1):
            try:
                guess = int(input(f"Попытка {attempt}/{attempts}: "))
                
                if guess == secret_number:
                    points = attempts - attempt + 1
                    self.score += points
                    self.games_played += 1
                    print(f"🎉 Поздравляю! Вы угадали за {attempt} попыток!")
                    print(f"Заработано очков: {points}")
                    return True
                elif guess < secret_number:
                    print("⬆️ Загаданное число больше")
                else:
                    print("⬇️ Загаданное число меньше")
                    
            except ValueError:
                print("Пожалуйста, введите число!")
        
        print(f"💔 Вы проиграли! Загаданное число было: {secret_number}")
        self.games_played += 1
        return False
    
    def show_stats(self):
        if self.games_played > 0:
            win_rate = (self.score / (self.games_played * 10)) * 100
            print(f"\n📊 Статистика:")
            print(f"Игр сыграно: {self.games_played}")
            print(f"Общий счёт: {self.score}")
            print(f"Процент побед: {win_rate:.1f}%")

def main():
    game = GuessGame()
    
    while True:
        print("\n=== Угадай число ===")
        print("1. Легкий (1-50, 10 попыток)")
        print("2. Средний (1-100, 7 попыток)")
        print("3. Сложный (1-200, 5 попыток)")
        print("4. Статистика")
        print("5. Выйти")
        
        choice = input("Выберите уровень: ")
        
        if choice == "1":
            game.play_game(50, 10)
        elif choice == "2":
            game.play_game(100, 7)
        elif choice == "3":
            game.play_game(200, 5)
        elif choice == "4":
            game.show_stats()
        elif choice == "5":
            game.show_stats()
            print("Спасибо за игру!")
            break
        else:
            print("Неверный выбор!")

if __name__ == "__main__":
    main()
