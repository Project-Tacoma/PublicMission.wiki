# EH's
Wenn eine Task als "Geschafft" angesehen werden soll, kann z.b. über ein Trigger dann das Tasksystem getriggert werden.
Hierzu einfach in die onActivation folgendes eintragen:
```sqf
["pt_onTaskCompleted", ["pt_exmapleTask1"]] call CBA_fnc_globalEvent;
```
Das was in den eckigen Klammern(Array) steht, ist der Name des Tasks.
Also der gleiche Name wie der Classname in der Config.

# Tasksystem
Das Tasksystem von Project Tacoma wurde so ausgelegt, dass es schon vieles dem Missionbauer abnimmt.
Wer nun einen neuen Task erstellen will geht wie folgt vor:
1. Die Datei mit dem Namen CfgTaskSystem.hpp öffnen
2. Dort unter dem Eintag ``` class CfgTaskSystem ``` eine neue Klasse anlegen. Diese könnte so aussehen.
```cpp
class pt_exmapleTask1 {

    name = "Example"; //Name of the task
    desc = "Example desc"; // Description of the task
    markerName = "pms_exampleTask1"; // The name of the empty marker that you have given in the mission
    taskType = "kill"; //https://community.bistudio.com/wiki/Arma_3_Tasks_Overhaul#Default_Task_Types:_Actions
    reward = 20 //How many tickets they get for this
    minPlayer = 5; //Min player who you need for this mission
    maxPlayer = 10; //Max player who you need for this mission

    //lists here all side tasks
    sideMissions[] = {"pt_exampleSideTask"};

    class sideTasks {

      class pt_exampleSideTask {

        name = "Example Side"
        desc = "Example Side desc!";
        markerName = "pms_exampleSideTask1"
        taskType = "scout";
        reward = 10;
        minPlayer = 2;
        maxPlayer = 4;

      };

    };

  };
```
**!!!WICHTIG!!!**
Wenn ihr keine Sidemissions definieren wollt, dann die Variable _sideMissions_ so definieren: 
```cpp
sideMissions[] = {};
```
3. Wenn dies nun alles getan ist, dann noch die Klasse(in unserem Beispiel pt_exmapleTask1) noch in das Array _tasks_ eintragen:
```cpp
tasks[] = {"_pt_exmapleTask1 "};
```
