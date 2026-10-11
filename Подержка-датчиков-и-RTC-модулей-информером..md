Через настроенный джейсон файл sensors.json ,температура ,давление ,влажность BME BMP 280. Доля углекислого газа SGP 30. Датчики Si70xx / SHT / HTU и RTC модули DS3231 ,DS1307 ,BM8563.                                                                                                                                          
Где true акктивирован. false отключен. RTC модуль выбираеться через "model" Для BM8563   1 ,DS32xx   2 ,DS1307   3.>                                       {
  "sensors":[
    {
      "type":"Bosch_BMx",
      "id":119,
      "enabled":true,
      "descr":"В помещении",
      "publish_rate":60,
      "destination":1
    },
    {
      "type":"SGP30",
      "id":88,
      "enabled":false,
      "descr":"Качество воздуха"
    },
    {
      "type":"Si70xx",
      "id":64,
      "enabled":true,
      "descr":"В помещении",
      "publish_rate":70,
      "destination":0
    },
    {
      "type":"RTC",
      "model":2,
      "id":81,
      "enabled":true,
      "descr":"RTC Clock"
    }
  ]    
}
         

    