# GameManager

### ✅ 게임매니저의 기능
- 게임매니저의 기능설명칸입니다

### 💻 GameManager Code
<details>
<summary>GameManager</summary>

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Reflection.Metadata.Ecma335;
using System.Text;
using System.Threading.Tasks;

namespace TeamProject2
{
    internal class GameManager
    {
        Player status = null;               // 플레이어 객체
        BattleScene battleScene = null;     // 배틀씬 객체
        InventoryScene invenScene = null;
        ShopScene shopScene = null;
        QuestScene questScene = null;

        public void ShowMainScene()
        {
            Console.Clear();

            if(status == null)  // status == null이면
            {
                Console.WriteLine("육회 던전에 오신 여러분 환영합니다.\n");

                Program.ColorDarkCyan("[ 닉네임 ]");
                Console.WriteLine("원하시는 이름을 설정해주세요.\n");

                Console.Write(">> ");

                string nameInput = Console.ReadLine();

                while (true)
                {
                    Console.Clear();

                    Program.ColorDarkCyan("[ 직업선택 ]");
                    Console.WriteLine("원하는 직업을 선택해주세요.\n");

                    Console.WriteLine("1. 전사");
                    Console.WriteLine("2. 마법사");
                    Console.WriteLine("3. 도적");
                    Console.WriteLine("4. 궁수");
                    Console.WriteLine("5. ?????\n");

                    Console.Write(">> ");

                    Random random = new Random();

                    string jobInput = Console.ReadLine();
                    int jobNumInput;

                    if (int.TryParse(jobInput, out jobNumInput))
                    {
                        if (jobNumInput == 1)
                        {
                            status = new Player(10, 100, 5, 10, nameInput, "전사", 15000, 50);    // Player 객체 생성
                            break;
                        }
                        else if (jobNumInput == 2)
                        {
                            status = new Player(13, 90, 5, 10, nameInput, "마법사", 15000, 50);
                            break;
                        }
                        else if (jobNumInput == 3)
                        {
                            status = new Player(15, 85, 5, 1, nameInput, "도적", 15000, 50);
                            break;
                        }
                        else if (jobNumInput == 4)
                        {
                            status = new Player(18, 80, 5, 1, nameInput, "궁수", 15000, 50);
                            break;
                        }
                        else if (jobNumInput == 5)
                        {
                            status = new Player(random.Next(10, 21), random.Next(80,101), 5, 1, nameInput, "?????", random.Next(0, 10001), random.Next(30, 81));
                            break;
                        }
                        else
                        {
                            Program.InputError();
                        }
                    }
                    else
                    {
                        Program.InputError();
                    }
                }
            }

            while (true)    // 무한 반복
            {
                // 게임 시작 화면 출력
                Console.Clear();

                Program.ColorDarkCyan("[ 마을 ]");

                Console.ForegroundColor = ConsoleColor.White;
                Console.WriteLine("\r\n=+=====================+++++++++++++++++++++++++++\r\n===========+***++++====+++++++++++++++++++++++++++\r\n++*++++=++++***++*++++*+++++++++++++++++++++++++++\r\n****++++++##***=+*#####*****##+++++++++++++++****+\r\n*****+++*###***==*####+=+++=+##+++++++++++++++**++\r\n******+*%%%%***=*####+=*####++##++++*++++++++****+\r\n******#%%%%%#***####+==*####+=+##*********++******\r\n*****##############*++++*******###*++++***********\r\n****##############*+++++++++++++###*+++++*#*******\r\n***###############*######=##########****++**#*****\r\n**################*#%%%##=##%%######*+*++++*#*****\r\n****##***######+#%*####*#=*###**##*++++**++*#*****\r\n**#****+******##########********###+********#*****\r\n*#****+***+++##%%##***********%####***+++******#**\r\n#*+**********#####**########**%#*#*#*******+++****\r\n##****###***####%#***#####%***%#*####**********+++\r\n#%#################**#####%***%############+++****\r\n#####*######*###########################*##***####");
                Console.ResetColor();

                Console.WriteLine("\n육회 던전에 오신 여러분 환영합니다.");
                Console.WriteLine("이제 전투를 시작할 수 있습니다.\n");

                Console.Write("1. ");
                Program.ColorYellow("상태 보기");
                Console.Write("2. ");
                Program.ColorDarkRed("전투 시작\n\n");
                
                Console.WriteLine("3. 인벤토리");
                Console.ForegroundColor= ConsoleColor.DarkCyan;
                Console.WriteLine("4. 상점");
                Console.ResetColor();
                Console.WriteLine("5. 퀘스트");

                Console.WriteLine();
                Console.WriteLine("0. 게임 종료\n");

                Console.WriteLine("원하시는 행동을 입력해주세요.");
                Console.Write(">> ");
                string input = Console.ReadLine();  // 입력

                switch(input)
                {
                    case "0":
                        return;
                    case "1":   // 1. 상태 보기 입력
                        ShowPlayerStatus();    // ShowPlayerStatus() 호출
                        break;
                    case "2":   // 2. 전투 시작 입력
                        GoDungeon();   // GoDungeon() 호출
                        break;
                    case "3":
                        ShowInventory();
                        break;
                    case "4":
                        GoShop();
                        break;
                    case "5":
                        ShowQuest();
                        break;
                    default:    // 1, 2 제외, 문자 입력 숫자 입력
                        Program.InputError(); // "잘못된 입력입니다." 출력
                        break;
                }
            }
        }

        public void ShowPlayerStatus()
        {
            while (true)                                               // 무한 반복
            {
                Console.Clear();

                Program.ColorDarkCyan("[ 상태 보기 ]");                      // 상태 보기 화면("캐릭터의 정보가 표시됩니다." 까지) 출력
                Console.WriteLine("캐릭터의 정보가 표시됩니다.\n");

                Console.WriteLine("=====================================");
                status.ShowStatus();                                   // Player.ShowStatus() 호출
                Console.WriteLine("=====================================");

                Console.WriteLine("\n0. 나가기\n");                    // 상태 보기 화면(나머지) 출력
                Console.WriteLine("원하시는 행동을 입력해주세요.");
                Console.Write(">> ");

                string input = Console.ReadLine();                     // 입력
                int num;

                if (int.TryParse(input, out num))                      
                {
                    if (num == 0)                                      // 0. 입력
                    {
                        return;                                        // ShowMainScene()으로 돌아가기
                    }
                    else                                               // 0 제외 숫자 입력
                    {
                        Console.WriteLine("잘못된 입력입니다.");       // "잘못된 입력입니다." 출력
                        Thread.Sleep(1000);
                    }
                }
                else                                                   // 문자 입력
                {
                    Console.WriteLine("잘못된 입력입니다.");           // "잘못된 입력입니다." 출력
                    Thread.Sleep(1000);
                }
            }   
        }

        public void GoDungeon()
        {
            if (battleScene == null) // Battle == null이면
                battleScene = new BattleScene(status); // Battle 객체 생성

            if (battleScene.MonsterSpawn() == false) // Battle.MonsterSpawn() 수행이 실패하면
            {
                // 에러 경고 문자열 출력 후 ShowMainScene()으로 돌아가기
                Console.WriteLine("error");
                return;
            }

            else// Battle.MonsterSpawn() 수행이 성공하면
            {
                // Battle.ShowBattle() 수행
                battleScene.ShowBattle();
            }
        }

        public void StartScene()
        {
            Console.ForegroundColor = ConsoleColor.Cyan;
            Console.WriteLine("           ______  _____  ____              ");
            Console.WriteLine("           | ___ \\|  _  |/ ___|             ");
            Console.WriteLine("           | |_/ /| |/' / /___              ");
            Console.WriteLine("           | ___ \\|  /| | ___ \\             ");
            Console.WriteLine("           | |_/ /\\ |_/ / \\_/ |             ");
            Console.WriteLine("           \\____/  \\___/\\_____/             ");
            Console.WriteLine("");
            Console.WriteLine("______ _   _ _   _ _____  _____ _____ _   _ ");
            Console.WriteLine("|  _  \\ | | | \\ | |  __ \\|  ___|  _  | \\ | |");
            Console.WriteLine("| | | | | | |  \\| | |  \\/| |__ | | | |  \\| |");
            Console.WriteLine("| | | | | | | . ` | | __ |  __|| | | | . ` |");
            Console.WriteLine("| |/ /| |_| | |\\  | |_\\ \\| |___\\ \\_/ / |\\  |");
            Console.WriteLine("|___/  \\___/\\_| \\_/\\____/\\____/ \\___/\\_| \\_/");
            Console.ResetColor();
            Console.WriteLine("=============================================");
            Console.WriteLine("             PRESS ANY BUTTON");
            Console.WriteLine("=============================================");
            Console.ReadKey();

            ShowMainScene();        // GameManager의 ShowMainScene() 함수 수행
        }

        public void ShowInventory()
        {
            if (invenScene == null)
                invenScene = new InventoryScene(status);

            if (null == invenScene)
            {
                // 에러 경고 문자열 출력 후 ShowMainScene()으로 돌아가기
                Console.WriteLine("error");
                return;
            }
            else
            {
                invenScene.ShowInven();
            }
        }

        public void GoShop()
        {
            if (shopScene == null)
                shopScene = new ShopScene(status);

            shopScene.ShowShop();
        }

        public void ShowQuest()
        {
            if (questScene == null)
                questScene = new QuestScene(status);

            questScene.ShowQuest();
        }
    }
}

```
</details>



# ItemManager

### ✅ 아이템매니저의 기능
- 기능설명칸입니다

### 💻 ItemManager Code
<details>
<summary>ItemManager</summary>

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace TeamProject2
{
    internal class ItemManager
    {
        private static ItemManager Instance = null;

        Dictionary<ItemType, List<BaseItem>> itemDict = null;

        private ItemManager()
        {
            itemDict = new Dictionary<ItemType, List<BaseItem>>();

            for (ItemType itemType = ItemType.Weapon; itemType <= ItemType.Potion_Exp; ++itemType)
                itemDict.Add(itemType, new List<BaseItem>());

            itemDict[ItemType.Weapon].Add(new BaseItem("낡은 검", "쉽게 볼 수 있는 낡은 검입니다.", ItemType.Weapon, 2, 600));
            itemDict[ItemType.Weapon].Add(new BaseItem("낡은 활", "어디서든 볼 수 있는 낡은 활입니다.", ItemType.Weapon, 2, 600));
            itemDict[ItemType.Weapon].Add(new BaseItem("오래된 지팡이", "많은 이들의 손을 거친 지팡이입니다.", ItemType.Weapon, 2, 600));

            itemDict[ItemType.Weapon].Add(new BaseItem("바스타드 소드", "검이라고 생각하기 어렵습니다.", ItemType.Weapon, 10, 2500));
            itemDict[ItemType.Weapon].Add(new BaseItem("초승달", "고대 엘프들이 직접 만든 활입니다.", ItemType.Weapon, 15, 3000));
            itemDict[ItemType.Weapon].Add(new BaseItem("불길한 스태프", "어딘가 불길함이 느껴지는 스태프입니다.", ItemType.Weapon, 20, 3500));

            itemDict[ItemType.Armor_Head].Add(new BaseItem("철 투구", "투박한 철 투구입니다.(생각보다 단단합니다.)", ItemType.Armor_Head, 5, 1000));
            itemDict[ItemType.Armor_Chest].Add(new BaseItem("무쇠 갑옷", "무쇠로 만들어져 튼튼한 갑옷입니다.", ItemType.Armor_Chest, 9, 2000));
            itemDict[ItemType.Armor_Pants].Add(new BaseItem("사슬 바지", "치명상을 막아줄 수 있는 사슬 바지입니다.", ItemType.Armor_Pants, 7, 1500));

            itemDict[ItemType.Potion_Atk].Add(new BaseItem("프로틴 물약", "마시면 공격력이 상승할 것 같은 물약입니다.", ItemType.Potion_Atk, 3, 500));
            itemDict[ItemType.Potion_Dfs].Add(new BaseItem("경질화 물약", "마시면 몸이 단단해지는 물약입니다.", ItemType.Potion_Dfs, 3, 500));
            itemDict[ItemType.Potion_HP].Add(new BaseItem("회복 물약", "마시면 체력을 회복시켜 주는 물약입니다.", ItemType.Potion_HP, 10, 1000));
            itemDict[ItemType.Potion_MP].Add(new BaseItem("마나 회복 물약", "마시면 MP를 회복시켜 주는 물약입니다.", ItemType.Potion_MP, 10, 1000));
            itemDict[ItemType.Potion_Exp].Add(new BaseItem("경험의 물약", "마시면 경험치를 증가시키는 물약입니다.", ItemType.Potion_Exp, 30, 3000));
        }

        public static ItemManager GetInstance()
        {
            if (null == Instance)
                Instance = new ItemManager();

            return Instance;
        }

        public void AddItems(List<BaseItem> items)
        {
            foreach (KeyValuePair<ItemType, List<BaseItem>> typeItems in itemDict)
            {
                foreach (BaseItem item in typeItems.Value)
                    items.Add(new BaseItem(item));
            }
        }

        public BaseItem FindItem(ItemType type, string name)
        {
            BaseItem findItem = null;

            foreach (BaseItem item in itemDict[type])
            {
                if (name == item.Name)
                    findItem = item;
            }

            return findItem;
        }
    }
}

```
</details>



# QuestManager

### ✅ 퀘스트매니저의 기능
- 퀘스트매니저의 기능설명칸입니다

### 💻 QuestManager Code
<details>
<summary>QuestManager</summary>

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace TeamProject2
{
    internal class QuestManager
    {
        private static QuestManager Instance = null;

        public List<Quest> QuestList { get; private set; } = null;
        public List<Quest> ProgressList { get; private set; } = null;

        public Player Status { get; private set; } = null;

        private QuestManager()
        {
            QuestList = new List<Quest>();
            ProgressList = new List<Quest>();

            List<KeyValuePair<ItemType, string>> rewards = new List<KeyValuePair<ItemType, string>>();

            rewards.Add(new KeyValuePair<ItemType, string>(ItemType.Weapon, "낡은 검"));
            QuestList.Add(new HuntQuest(
                1,
                "마을을 위협하는 미니언 처치",
                5,
                "미니언",
                QuestState.StandBy,
                5,
                rewards,
                "이봐! 마을 근처에 미니언들이 너무 많아졌다고 생각하지 않나?\n" +
                "마을 주민들의 안전을 위해서라도 저것들 수를 좀 줄여야 한다고!\n" +
                "모험가인 자네가 좀 처치해주게!\n"
                ));

            rewards.Clear();
            rewards.Add(new KeyValuePair<ItemType, string>(ItemType.Armor_Head, "철 투구"));
            QuestList.Add(new EquipQuest(
                2,
                "장비를 장착해보자",
                ItemType.Weapon,
                "낡은 검",
                QuestState.StandBy,
                10,
                rewards,
                "이런! 아직 제대로 된 무기도 사용하지 않는군?\n" +
                "무기는 자네의 공격력을 더욱 높여주는 아이템이라네.\n" +
                "낡은 검을 장착하고 오면 내 믿음직한 방어구를 하나 줌세!\n"
                ));

            rewards.Clear();
            rewards.Add(new KeyValuePair<ItemType, string>(ItemType.Potion_HP, "회복 물약"));
            rewards.Add(new KeyValuePair<ItemType, string>(ItemType.Potion_MP, "마나 회복 물약"));
            QuestList.Add(new LevelupQuest(
                3,
                "더욱 더 강해지기!",
                2,
                QuestState.StandBy,
                20,
                rewards,
                "던전에서 몬스터를 사냥하고 경험을 쌓아보게나.\n" +
                "경험이 쌓일수록 자네는 더욱 더 성장하게 된다네.\n" +
                "2레벨이 된 후 찾아오면 사냥에 도움이 될 아이템을 주겠네.\n"
                ));
        }

        public static QuestManager GetInstance()
        {
            if (null == Instance)
                Instance = new QuestManager();

            return Instance;
        }

        public void PlayerSetting(Player _status)
        {
            Status = _status;
        }

        public void PrintQuests()
        {
            foreach (Quest quest in QuestList)
                quest.PrintShortInfo();
        }

        public void PrintParticularQuest(int index)
        {
            Console.WriteLine($"{QuestList[index].Name}\n");

            Console.WriteLine($"{QuestList[index].Desc}");

            QuestList[index].PrintGoal();
            Console.WriteLine();

            QuestList[index].PrintRewards();

            Console.WriteLine();

            if (QuestState.StandBy == QuestList[index].CurrentState)
            {
                Console.WriteLine("1. 수락");
                Console.WriteLine("2. 거절");
            }
            else
            {
                Console.WriteLine("1. 보상 받기");
                Console.WriteLine("2. 돌아가기");
            }
        }

        public void AcceptQuest(int index)
        {
            QuestList[index].CurrentState = QuestState.Progress;

            ProgressList.Add(QuestList[index]);
        }

        public void ClearQuest(int index)
        {
            QuestList[index].GetRewards(Status);

            QuestList[index].CurrentState = QuestState.Finish;

            foreach (Quest quest in ProgressList)
            {
                if (QuestList[index] == quest)
                {
                    ProgressList.Remove(quest);
                    break;
                }
            }
        }
    }
}

```
</details>



# SkillManager

### ✅ 스킬매니저의 기능
- 스킬매니저의 기능설명칸입니다

### 💻 SkillManager Code
<details>
<summary>SkillManager</summary>

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace TeamProject2
{
    internal class SkillManager
    {
        private static SkillManager Instance = null;

        Dictionary<string, List<Skill>> skillDict = null;

        private SkillManager()
        {
            skillDict = new Dictionary<string, List<Skill>>();

            skillDict.Add("전사", new List<Skill>());
            skillDict.Add("마법사", new List<Skill>());
            skillDict.Add("궁수", new List<Skill>());
            skillDict.Add("도적", new List<Skill>());
            skillDict.Add("?????", new List<Skill>());
            
            skillDict["전사"].Add(new Skill("알파 스트라이크", 10, "강력한 일격입니다.", 1, SkillType.Single, 2f, 2f, 1, 1));
            skillDict["전사"].Add(new Skill("더블 스트라이크", 15, "빠르게 두 명의 적을 공격합니다.", 2, SkillType.Random, 1.3f, 1.5f, 2, 1));
            skillDict["전사"].Add(new Skill("팔척뛰기", 40, "눈에 보이지 않는 속도로 8번 공격합니다.", 5, SkillType.Multi, 1f, 1.3f, 1, 8));

            skillDict["마법사"].Add(new Skill("파이어 볼", 10, "기본적인 화염구입니다.", 1, SkillType.Single, 3f, 3f, 1, 1));
            skillDict["마법사"].Add(new Skill("썬더 볼트", 20, "하늘에서 번개를 내려쳐 적을 공격합니다.", 3, SkillType.Random, 1f, 2f, 3, 1));
            skillDict["마법사"].Add(new Skill("메테오", 50, "운석을 떨어뜨리는 최상급 화염 마법입니다.", 5, SkillType.All, 5f, 5f, 0, 1));

            skillDict["궁수"].Add(new Skill("더블 샷", 10, "빠르게 두 발의 화살을 발사합니다.", 1, SkillType.Random, 1f, 1f, 1, 1));
            skillDict["궁수"].Add(new Skill("애로우 봄", 15, "폭탄이 달린 화살을 발사합니다.", 2, SkillType.Single, 2.5f, 2.5f, 1, 1));
            skillDict["궁수"].Add(new Skill("래피드 샷", 20, "한 번에 세 발의 화살을 발사합니다.", 3, SkillType.Multi, 1.1f, 1.3f, 1, 3));

            //skillDict["도적"].Add(new Skill("더블 샷", 10, "빠르게 두 발의 화살을 발사합니다.", 1, SkillType.Random, 1f, 1f, 1, 1));
            //skillDict["도적"].Add(new Skill("애로우 봄", 15, "폭탄이 달린 화살을 발사합니다.", 2, SkillType.Single, 2.5f, 2.5f, 1, 1));
            //skillDict["도적"].Add(new Skill("래피드 샷", 20, "한 번에 세 발의 화살을 발사합니다.", 3, SkillType.Multi, 1.1f, 1.3f, 1, 3));

            //skillDict["?????"].Add(new Skill("알파 스트라이크", 10, "강력한 일격입니다.", 1, SkillType.Single, 2f, 2f, 1, 1));
            //skillDict["?????"].Add(new Skill("더블 스트라이크", 15, "빠르게 두 명의 적을 공격합니다.", 2, SkillType.Random, 1.3f, 1.5f, 2, 1));
            //skillDict["?????"].Add(new Skill("팔척뛰기", 40, "눈에 보이지 않는 속도로 8번 공격합니다.", 5, SkillType.Multi, 1f, 1.3f, 1, 8));

            //skillDict["?????"].Add(new Skill("썬더 볼트", 20, "하늘에서 번개를 내려쳐 적을 공격합니다.", 3, SkillType.Random, 1f, 2f, 3, 1));
            //skillDict["?????"].Add(new Skill("메테오", 50, "운석을 떨어뜨리는 최상급 화염 마법입니다.", 5, SkillType.All, 5f, 5f, 1, 1));
            //skillDict["?????"].Add(new Skill("파이어 볼", 10, "기본적인 화염구입니다.", 1, SkillType.Single, 3f, 3f, 1, 1));

            //skillDict["?????"].Add(new Skill("더블 샷", 10, "빠르게 두 발의 화살을 발사합니다.", 1, SkillType.Random, 1f, 1f, 1, 1));
            //skillDict["?????"].Add(new Skill("애로우 봄", 15, "폭탄이 달린 화살을 발사합니다.", 2, SkillType.Single, 2.5f, 2.5f, 1, 1));
            //skillDict["?????"].Add(new Skill("래피드 샷", 20, "한 번에 세 발의 화살을 발사합니다.", 3, SkillType.Multi, 1.1f, 1.3f, 1, 3));
        }

        public static SkillManager GetInstance()
        {
            if (null == Instance)
                Instance = new SkillManager();

            return Instance;
        }

        public void GetSkills(string job, List<Skill> skills)
        {
            foreach (Skill skill in skillDict[job])
            {
                Skill addSkill = new Skill(skill);

                skills.Add(addSkill);
            }
        }
    }
}

```
</details>


