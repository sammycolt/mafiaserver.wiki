Welcome to the mafiaserver wiki!

tv OS:
1)/api/tv/create_game - создаёт игру
input: нет
output: {'joinCode': код для присоединения, 'game_id': длинный код игры}

2)/api/tv/get_current_user_list - возвращает список присоединившихся пользователей
input: game_id = длинный код игры
output: {'users': [список пользователей со всеми полями]}
пример ответа:
{
  "users": [
    {
      "id": 1,
      "image_url": "abs",
      "is_alive": true,
      "name": "VAKA VAKA",
      "role": "civilian"
    },
    {
      "id": 2,
      "image_url": "a",
      "is_alive": true,
      "name": "Other User",
      "role": "civilian"
    }
  ]
}

3)/api/tv/start_game - начинает игру
input: game_id = длинный код игры
output: {"result" : "success"}

4)/api/tv/get_current_voting - возращает текущее голосование
input: join_id = короткий код
output: {'voting': текущее голосование}
пример:
{
   "voting": 
   [
      {
         "1": 
         [2, 3]}, {"2": []}, {"3": []}, {"4": []}, {"5": []}, {"6": [8,10]}, {"7": [9]}, {"8": [5, 2]}
   ]
}

5)/api/tv/wait_for_voting_end - ожидает конца голосования
input: join_id = короткий код игры
output: {"result" : "error"} - если голосование ещё не окончилось
        {"result" : "success"} - если голосование закончено, но это был день знакомства
        {"result" : "success"} - {"result": "success", "killed": id убитого пользователя, "winner": какая команда победила, если игра закончена или пустая строка, если игра ещё не закончена}

6)/api/tv/wait_for_mafia_voting_end - ожидание конца голосования мафии
input: join_id = короткий код игры
output: {"result" : "error"} - если голосование ещё не окончилось
        {"result" : "success"} - если голосование закончено, но это был день знакомства
        {"result" : "success"} - {"result": "success", "killed": id убитого пользователя, "winner": какая команда победила, если игра закончена или пустая строка, если игра ещё не закончена}