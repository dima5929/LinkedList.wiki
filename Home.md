Welcome to the LinkedList wiki!
Сегодня мы узнаем что такое LinkedList.
LinkedList является двусвязным списком,в LinkedList есть ссылка на предыдущий и следующий элемент.По этим ссылкам можно переходить от одного элемента к другому.

Пример создания:


1  public class Main {
2
3    public static void main(String[] args) {
4
5        String str1 = new String("Hello !");
6        String str2 = new String("My name is Dima");
7        String str3 = new String("I live in Kharkiv");
8
9        LinkedList<String> earlBio = new LinkedList<>();
10       earlBio.add(str1);
11       earlBio.add(str2);
12       earlBio.add(str3);
13
14
15       System.out.println(earlBio);
16
17   }
18  }

Вывод:[Hello! My name is Dima, I live in Kharkiv].

добавление нового элемента делается с помощью метода add().
Пример:
earlBio.add(str2);

Если элементы связанные,то в них есть  ссылки next и previous.
Элементы LinkedList являются единым списком именно благодаря вот этой цепочке ссылок. Внутри LinkedList нет массива, как в ArrayList.
Вся работа с LinkedList сводится к изменению ссылок.
У LinkedList есть много общих с ArrayList методов.
Например, такие методы как add(),remove(),indexOf(),clear(),contains() (содержится ли элемент в списке), set() (вставка элемента с заменой) и size() есть в обоих классах.
Однако,у LinkedList есть отдельные методы для работы с началом и концом списка, которых нет в ArrayList:
addFirst(), addLast(): методы для добавления элемента в начало или конец списка.
Вставка и удаление в середину LinkedList устроены гораздо проще, чем в ArrayList,мы просто переопределяем ссылки соседних элементов,а ненужный элемент “выпадает” из цепочки ссылок.




