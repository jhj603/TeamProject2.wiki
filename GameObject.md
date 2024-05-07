# Inventory
### ✅ 인벤토리의 기능
- 기능설명칸입니다

### 💻 Inventory Code
<details>
<summary>Inventory</summary>

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading;
using System.Threading.Tasks;

namespace TeamProject2
{
    internal class Inventory
    {
        public List<BaseItem> EquipableItems { get; private set; } = null;
        public List<BaseItem> Potions { get; private set; } = null;

        public Dictionary<ItemType, BaseItem> EquipItems = null;

        Player status = null;

        public Inventory(Player _status)
        {
            status = _status;

            EquipableItems = new List<BaseItem>();

            EquipItems = new Dictionary<ItemType, BaseItem>();

            for (ItemType i = ItemType.Weapon; i < ItemType.Potion_HP; ++i)
                EquipItems.Add(i, null);

            Potions = new List<BaseItem>();
        }

        public void AddItem(BaseItem item)
        {
            if (ItemType.Potion_HP > item.Type)
                EquipableItems.Add(new BaseItem(item));
            else
                Potions.Add(new BaseItem(item));
        }

        public BaseItem SellItem(int index, out int cost)
        {
            BaseItem item = null;

            if (EquipableItems.Count < index)
            {
                item = Potions[index - EquipableItems.Count - 1];

                cost = (int)(item.Gold * 0.85f);

                Potions.RemoveAt(index - EquipableItems.Count - 1);

                return item;
            }

            if (EquipItems[EquipableItems[index - 1].Type] == EquipableItems[index - 1])
                EquipItems[EquipableItems[index - 1].Type] = null;

            item = EquipableItems[index - 1];

            cost = (int)(item.Gold * 0.85f);

            EquipableItems.RemoveAt(index - 1);

            return item;
        }

        public void Equip(int index)
        {
            if (EquipItems[EquipableItems[index].Type] == EquipableItems[index])
            {
                if (ItemType.Weapon == EquipableItems[index].Type)
                    status.IncreaseAtk -= EquipableItems[index].Increase;
                else
                    status.IncreaseDfs -= EquipableItems[index].Increase;

                EquipItems[EquipableItems[index].Type] = null;
            }
            else
            {
                if (null != EquipItems[EquipableItems[index].Type])
                {
                    if (ItemType.Weapon == EquipableItems[index].Type)
                        status.IncreaseAtk -= EquipItems[EquipableItems[index].Type].Increase;
                    else
                        status.IncreaseDfs -= EquipItems[EquipableItems[index].Type].Increase;
                }

                EquipItems[EquipableItems[index].Type] = EquipableItems[index];

                if (ItemType.Weapon == EquipableItems[index].Type)
                    status.IncreaseAtk += EquipableItems[index].Increase;
                else
                    status.IncreaseDfs += EquipableItems[index].Increase;

                QuestManager questManager = QuestManager.GetInstance();

                if (null != questManager)
                {
                    EquipQuest equipQuest = null;

                    foreach (Quest quest in questManager.ProgressList)
                    {
                        equipQuest = (quest as EquipQuest);

                        if (null != equipQuest)
                            equipQuest.CheckFinish(EquipableItems[index].Type, EquipableItems[index].Name);
                    }
                }
            }
        }

        public BaseItem UsePotion(int index)
        {
            BaseItem item = Potions[index];

            Potions.RemoveAt(index);

            return item;
        }

        public int PrintInven(bool isIndex = false)
        {
            int i = 1;

            foreach (BaseItem item in EquipableItems)
            {
                Console.Write(" - ");

                if (isIndex)
                {
                    Console.Write($"[{i}] ");
                    ++i;
                }

                item.PrintItemInfo();

                Console.WriteLine($"|{item.Gold * 0.85f} G");
            }

            Console.WriteLine();

            foreach (BaseItem item in Potions)
            {
                Console.Write(" - ");

                if (isIndex)
                {
                    Console.Write($"[{i}] ");
                    ++i;
                }

                item.PrintItemInfo();

                Console.WriteLine($"|{item.Gold * 0.85f} G");
            }

            return EquipableItems.Count + Potions.Count;
        }

        public void PrintEquip()
        {
            Console.WriteLine("[아이템 목록]");

            for (int i = 0; i < EquipableItems.Count; ++i)
            {
                Console.Write($" - {i + 1} ");

                if (EquipItems[EquipableItems[i].Type] == EquipableItems[i])
                {
                    Console.ForegroundColor = ConsoleColor.Green;
                    Console.Write("[E] ");
                    Console.ResetColor();
                }

                EquipableItems[i].PrintItemInfo();

                Console.WriteLine();
            }
        }

        public void PrintPotions()
        {
            Console.WriteLine("[아이템 목록]");

            for (int i = 0; i < Potions.Count; ++i)
            {
                Console.Write($" - {i + 1} ");

                Potions[i].PrintItemInfo();

                Console.WriteLine();
            }
        }
    }
}

```
</details>



# Item
### ✅ 아이템의 기능
- 기능설명칸입니다

### 💻 Item Code
<details>
<summary>Item</summary>

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace TeamProject2
{
    enum ItemType
    {
        Weapon,
        Armor_Head,
        Armor_Chest,
        Armor_Pants,
        Potion_HP,
        Potion_MP,
        Potion_Atk,
        Potion_Dfs,
        Potion_Exp,
        ItemTypeEnd
    }

    internal class BaseItem
    {
        public string Name { get; private set; }
        public string Desc { get; private set; }
        public ItemType Type { get; private set; }
        public int Gold { get; private set; }
        public int Increase { get; private set; }

        public BaseItem(string name, string desc, ItemType type, int increase, int gold)
        {
            Name = name;
            Desc = desc;
            Type = type;
            Gold = gold;
            Increase = increase;
        }

        public BaseItem(BaseItem item)
        {
            Name = item.Name;
            Desc = item.Desc;
            Type = item.Type;
            Gold = item.Gold;
            Increase = item.Increase;
        }

        public void PrintItemInfo()
        {
            Console.Write($"{Name, 14}\t|");
            switch (Type)
            {
                case ItemType.Weapon:
                    Console.Write($"{"공격력",6}+{Increase}\t|");
                    break;
                case ItemType.Armor_Head:
                case ItemType.Armor_Chest:
                case ItemType.Armor_Pants:
                    Console.Write($"{"방어력", 6}+{Increase}\t|");
                    break;
                case ItemType.Potion_Atk:
                    Console.Write($"{"공격력 영구", 7}+{Increase}\t|");
                    break;
                case ItemType.Potion_Dfs:
                    Console.Write($"{"방어력 영구", 7}+{Increase}\t|");
                    break;
                case ItemType.Potion_Exp:
                    Console.Write($"{"경험치", 6}+{Increase}\t|");
                    break;
                case ItemType.Potion_HP:
                    Console.Write($"{"체력", 6}+{Increase}\t|");
                    break;
                case ItemType.Potion_MP:
                    Console.Write($"{"MP", 6}+{Increase}\t|");
                    break;
            }
            Console.Write($"{Desc, 28}\t");
        }
    }
}

```
</details>



# Monster
### ✅ 몬스터의 기능
- 기능설명칸입니다

### 💻 Monster Code
<details>
<summary>Monster</summary>

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace TeamProject2
{
    internal class Monster
    {
        // private으로 접근 제한해놨으므로
        // Monster 클래스 외부에서 사용하려면 프로퍼티를 적용해야 함
        private int attack = 0;

        private int hp = 0;

        private int level = 0;

        private int maxhp = 0;

        private string name = null;

        public Monster(int level, string name, int hp, int attack)
        {
            this.attack = attack;
            this.hp = hp;
            this.level = level;
            this.name = name;

            rand = new Random();
        }
        // Monster 클래스 외부에서 사용하려면 프로퍼티를 적용해야 함
        public int Attack
        {
            get { return attack; }
            set {  attack = value; }
        }
        public int Hp
        {
            get { return hp; }
            set { hp = value; }
        }
        public int Level
        {
            get { return level; }
            set { level = value; }
        }
        public string Name
        {
            get { return name; }
            set { name = value; }
        }

        public bool IsCritical { get; protected set; } = false;
        public int CurrentDamage { get; private set; }
        int percent = 0;
        int error = 0;
        Random rand = null;


        public void MonsterAttack(Player player)
        {
            IsCritical = false;

            percent = rand.Next(0, 100);

            if (15 > percent)
            {
                IsCritical = true;

                CurrentDamage = (int)(Attack * 1.6f);
            }
            else
            {
                error = (int)Math.Ceiling(Attack * 0.1f);
                CurrentDamage = rand.Next((int)(Attack - error), (int)(Attack + error + 1));
            }

            player.Hp -= CurrentDamage;    // player hp에서 monster의 attack을 뺌

            if(player.Hp <= 0)    // player의 hp가 0 이하라면
            {
                player.Hp = 0;    // player의 hp = 0     
            }
        }

        public void ShowMonsterStatus()     
        {
            Console.Write("Lv.");
            Console.Write($"{Level}   ");
            Console.Write(ConsoleUtility.PadRightForMixedText(Name, 13));
            Console.ResetColor();

            // HP 0 이면 Dead 나옴
            if (0 == Hp)
            {
                Console.ForegroundColor = ConsoleColor.DarkRed;
                Console.WriteLine(" Dead");
                Console.ResetColor();
            }
            else
            {
                // 레벨, 이름, hp로 문자열 출력
                Console.ForegroundColor = ConsoleColor.Red;
                Console.WriteLine($" HP {Hp}");
                Console.ResetColor();
            }
        }

        public bool IsDodge()
        {
            percent = rand.Next(0, 100);

            if (10 > percent)
                return true;

            return false;
        }
    }
}

```
</details>



# Player
### ✅ 플레이어의 기능
- 기능설명칸입니다

### 💻 Player Code
<details>
<summary>Player</summary>

```
using System;
using System.Collections.Generic;
using System.ComponentModel.Design;
using System.Linq;
using System.Text;
using System.Threading;
using System.Threading.Tasks;

namespace TeamProject2
{
    internal class Player
    {
        // private으로 접근 제한해놨으므로
        // Player 클래스 외부에서 사용하려면 프로퍼티를 적용해야 함
        public float Attack
        {
            get { return attack; }
            set { attack = value; }
        }
        public int Level
        {
            get { return level; }
            set { level = value; }
        }
        public int Hp
        {
            get { return hp; }
            set { hp = value; }
        }
        public string Name
        {
            get { return name; }
            set { name = value; }
        }
        public int CurrentDamage
        {
            get { return currentDamage; }
        }
        public int Gold
        {
            get { return gold; }
            set { gold = value; }
        }

        public int CurrentDungeon { get; private set; } = 1;
        public int CurrentSkillCount { get; private set; } = 0;
        public int Exp { get; private set; } = 0;
        public int MaxExp { get; private set; } = 10;
        public int IncreaseExp { get; private set; } = 25;
        public List<Skill> Skills { get; private set; } = null;
        public bool IsCritical { get; private set; } = false;
        public int MP { get; private set; }
        public int MaxMP { get; private set; }
        public float IncreaseAtk { get; set; } = 0f;
        public int IncreaseDfs { get; set; } = 0;

        int percent = 0;
        int error = 0;
        Random rand = null;

        Inventory inventory = null;

        private float attack = 0;            // 공격력

        private int hp = 0;                // HP

        private int defense = 0;           // 방어력

        private int level = 0;             // 레벨

        private string name = null;        // 이름

        private string job = null;         // 직업

        private int gold = 0;              // 소지금

        private int maxhp = 0;             // 최대 HP

        private int currentDamage = 0;

        public Player (int attack, int hp, int defense, int level, string name, string job, int gold, int mp)
        {
            this.attack = attack;
            this.hp = hp;
            this.defense = defense;
            this.level = level;
            this.name = name;
            this.job = job;
            this.gold = gold;
            this.maxhp = hp;
            this.MP = mp;
            this.MaxMP = mp;

            rand = new Random();  // 랜덤객채를 생성

            Skills = new List<Skill>();

            SkillManager skillManager = SkillManager.GetInstance();

            skillManager.GetSkills(this.job, Skills);

            foreach (Skill skill in Skills)
            {
                if (skill.Level <= level)
                    ++CurrentSkillCount;
            }

            inventory = new Inventory(this);
        }

        public void ShowStatus()
        {
            // 플레이어 필드를 사용해 문자열 생성 후 출력
            if (10 > level)
                Console.WriteLine($"Lv. {0:D1}{level}");
            else
                Console.WriteLine($"Lv. {level}");

            Console.Write($"{"닉네임",-3} : ");
            Console.ForegroundColor = ConsoleColor.Cyan;
            Console.Write($"{name}");
            Console.ResetColor();
            Console.WriteLine($" ( {job} )\n");

            Console.Write($"{"공격력", -3} : {Attack + IncreaseAtk} ");

            if (0f < IncreaseAtk)
                Console.WriteLine($"(+ {IncreaseAtk})");
            else
                Console.WriteLine();

            Console.Write($"{"방어력", -3} : {defense + IncreaseDfs} ");

            if (0 < IncreaseDfs)
                Console.WriteLine($"(+ {IncreaseDfs})");
            else
                Console.WriteLine();

            Console.ForegroundColor = ConsoleColor.Red;
            Console.Write($"{"체  력", -3}");
            Console.ResetColor();
            Console.Write(" : ");
            Console.ForegroundColor = ConsoleColor.Red;
            Console.WriteLine($"{hp}");
            Console.ResetColor();

            Console.ForegroundColor= ConsoleColor.DarkYellow;
            Console.Write($"{"소지금", -3}");
            Console.ResetColor();
            Console.Write(" : ");
            Console.ForegroundColor = ConsoleColor.DarkYellow;
            Console.WriteLine($"{gold} G");
            Console.ResetColor();

            Console.WriteLine();
            Console.WriteLine($"M   P  : {MP}");
            Console.WriteLine("[스킬]");

            PrintSkills();
        }

        public void PlayerAttack(Monster monster)
        {
            IsCritical = false;

            percent = rand.Next(0, 100);

            if (15 > percent)
            {
                IsCritical = true;

                currentDamage = (int)((Attack + IncreaseAtk) * 1.6f);
            }
            else
            {
                error = (int)Math.Ceiling((Attack + IncreaseAtk) * 0.1f);
                currentDamage = rand.Next((int)((Attack + IncreaseAtk) - error), (int)((Attack + IncreaseAtk) + error + 1));         // 공격력 오차범위 생성
            }

            // monster의 hp에서 player의 attack을 뺌
            monster.Hp -= currentDamage;
            // monster의 hp가 0 이하라면
            if (monster.Hp <= 0)
            {
                // monster의 hp = 0
                monster.Hp = 0;

                QuestManager questManager = QuestManager.GetInstance();

                if (null != questManager)
                {
                    HuntQuest huntQuest = null;

                    foreach (Quest quest in questManager.ProgressList)
                    {
                        huntQuest = (quest as HuntQuest);

                        if (null != huntQuest)
                            huntQuest.CheckFinish(monster);
                    }
                }
            }
        }

        public void ShowDungeonStatus()
        {
            // 레벨, 이름, 직업으로 문자열 생성 후 출력
            Console.Write($"Lv. {0:D1}{level} ");
            Console.ForegroundColor = ConsoleColor.Cyan;
            Console.Write($"{name}");
            Console.ResetColor();
            Console.WriteLine($" ( {job} )");

            // HP로 문자열 생성 후 출력
            Console.ForegroundColor = ConsoleColor.Red;
            Console.Write($"HP  {hp}");
            Console.ResetColor();
            Console.Write(" / ");
            Console.ForegroundColor = ConsoleColor.Red;
            Console.WriteLine($"{maxhp}");
            Console.ResetColor();

            Console.ForegroundColor = ConsoleColor.Blue;
            Console.Write($"MP  {MP}");
            Console.ResetColor();
            Console.Write(" / ");
            Console.ForegroundColor = ConsoleColor.Blue;
            Console.WriteLine($"{MaxMP}");
            Console.ResetColor();
        }

        public bool IsDodge()
        {
            percent = rand.Next(0, 100);

            if (10 > percent)
                return true;

            return false;
        }

        public List<int> SkillAttack(int skillChoice, Monster monster)
        {
            List<int> Damages = Skills[skillChoice].GetSkillDamages((Attack + IncreaseAtk));

            foreach (int damage in Damages)
            {
                monster.Hp -= damage;
                // monster의 hp가 0 이하라면
                if (monster.Hp <= 0)
                {
                    // monster의 hp = 0
                    monster.Hp = 0;

                    QuestManager questManager = QuestManager.GetInstance();

                    if (null != questManager)
                    {
                        HuntQuest huntQuest = null;

                        foreach (Quest quest in questManager.ProgressList)
                        {
                            huntQuest = (quest as HuntQuest);

                            if (null != huntQuest)
                                huntQuest.CheckFinish(monster);
                        }
                    }

                    break;
                }
            }

            return Damages;
        }

        public void IncreaseDungeon()
        {
            ++CurrentDungeon;
        }

        public bool CanUseSkill(int skillIndex)
        {
            return MP >= Skills[skillIndex].Cost;
        }

        public void PrintSkills()
        {
            for (int i = 0; i < CurrentSkillCount; ++i)
            {
                Console.Write($"{i + 1}. ");
                Skills[i].PrintSkill();
            }
        }

        public void UseMP(int cost)
        {
            MP -= cost;

            if (0 > MP)
                MP = 0;
        }

        public int ShowInventory(bool isIndex = false)
        {
            return inventory.PrintInven(isIndex);
        }

        public void BuyItem(BaseItem item)
        {
            inventory.AddItem(item);
            Gold -= item.Gold;
        }

        public void GetItem(BaseItem item)
        {
            inventory.AddItem(item);
        }

        public BaseItem SellItem(int index)
        {
            int cost = 0;

            BaseItem item = inventory.SellItem(index, out cost);

            Gold += cost;

            return item;
        }

        public void PrintEquipable()
        {
            inventory.PrintEquip();
        }

        public int GetEquipSize()
        {
            return inventory.EquipableItems.Count;
        }

        public void Equip(int index)
        {
            inventory.Equip(index);
        }

        public void PrintPotions()
        {
            inventory.PrintPotions();
        }

        public int GetPotionSize()
        {
            return inventory.Potions.Count;
        }

        public void UsePotion(int index)
        {
            BaseItem usePotion = inventory.UsePotion(index);

            switch (usePotion.Type)
            {
                case ItemType.Potion_HP:
                    Hp += usePotion.Increase;

                    if (maxhp < Hp)
                        Hp = maxhp;
                    break;
                case ItemType.Potion_MP:
                    MP += usePotion.Increase;

                    if (MaxMP < MP)
                        MP = MaxMP;
                    break;
                case ItemType.Potion_Atk:
                    Attack += usePotion.Increase;
                    break;
                case ItemType.Potion_Dfs:
                    defense += usePotion.Increase;
                    break;
                case ItemType.Potion_Exp:
                    LevelUp(usePotion.Increase);
                    break;
            }
        }

        public void LevelUp(int exp)
        {
            Exp += exp;

            while (MaxExp < Exp)
            {
                ++Level;
                Exp -= MaxExp;
                MaxExp += IncreaseExp;
                IncreaseExp += 5;
                Attack += 0.5f;
                defense += 1;

                QuestManager questManager = QuestManager.GetInstance();

                if (null != questManager)
                {
                    LevelupQuest levelupQuest = null;

                    foreach (Quest quest in questManager.ProgressList)
                    {
                        levelupQuest = (quest as LevelupQuest);

                        if (null != levelupQuest)
                            levelupQuest.CheckFinish(Level);
                    }
                }
            }
        }
    }
}

```
</details>



# Quest (Equip, Hunt, Levelup)
### ✅ 퀘스트의 기능
- 기능설명칸입니다

### 💻 Quest Code
<details>
<summary>Quest</summary>

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace TeamProject2
{
    enum QuestState
    {
        StandBy,
        Progress,
        CanFinish,
        Finish
    }


    internal abstract class Quest
    {
        public string Name { get; protected set; }
        public string Desc { get; protected set; }
        public int Index { get; protected set; }
        public int RewardGold { get; protected set; }
        public QuestState CurrentState { get; set; }

        protected List<BaseItem> rewardItems = null;

        public Quest(int index, string name, int rewardGold, QuestState currentState, List<KeyValuePair<ItemType, string>> rewardItemsInfo, string desc)
        {
            Index = index;
            Name = name;
            Desc = desc;
            RewardGold = rewardGold;
            CurrentState = currentState;

            if (null != rewardItemsInfo)
            {
                rewardItems = new List<BaseItem>();

                ItemManager itemManager = ItemManager.GetInstance();

                if (null != itemManager)
                {
                    foreach (KeyValuePair<ItemType, string> itemInfo in rewardItemsInfo)
                        rewardItems.Add(new BaseItem(itemManager.FindItem(itemInfo.Key, itemInfo.Value)));
                }
            }
        }

        public void PrintShortInfo()
        {
            Console.Write($"{Index}. {Name} - ");

            switch (CurrentState)
            {
                case QuestState.StandBy:
                    Console.WriteLine("수락 가능");
                    break;
                case QuestState.Progress:
                    Console.WriteLine("진행 중");
                    break;
                case QuestState.CanFinish:
                    Console.WriteLine("완료 가능");
                    break;
                case QuestState.Finish:
                    Console.WriteLine("완료");
                    break;
            }
        }

        public abstract void PrintGoal();

        public void PrintRewards()
        {
            Console.WriteLine("- 보상 -");

            foreach (BaseItem item in rewardItems)
                Console.WriteLine(item.Name);

            Console.WriteLine($"{RewardGold} G");
        }

        public void GetRewards(Player player)
        {
            player.Gold += RewardGold;

            foreach (BaseItem item in rewardItems)
                player.GetItem(item);
        }
    }
}

```
</details>

<details>
<summary>Equip</summary>

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace TeamProject2
{
    internal class EquipQuest : Quest
    {
        public ItemType GoalItemType { get; private set; }
        public string GoalItemName { get; private set; }

        public EquipQuest(int index, string name, ItemType goalItemType, string goalName, QuestState currentState, int rewardGold, List<KeyValuePair<ItemType, string>> rewardItemsInfo, string desc)
            : base(index, name, rewardGold, currentState, rewardItemsInfo, desc)
        {
            GoalItemType = goalItemType;
            GoalItemName = goalName;
        }

        public void CheckFinish(ItemType itemType, string itemName)
        {
            if ((GoalItemType == itemType) && (GoalItemName == itemName))
                CurrentState = QuestState.CanFinish;
        }

        public override void PrintGoal()
        {
            Console.WriteLine($" - {GoalItemName} 장착");
        }
    }
}

```
</details>

<details>
<summary>Hunt</summary>

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace TeamProject2
{
    internal class HuntQuest : Quest
    {
        public int HuntCount { get; private set; } = 0;
        public int GoalCount { get; private set; }
        public string GoalMonsterType { get; private set; }

        public HuntQuest(int index, string name, int goal, string goalType, QuestState currentState, int rewardGold, List<KeyValuePair<ItemType, string>> rewardItemsInfo, string desc)
            : base(index, name, rewardGold, currentState, rewardItemsInfo, desc)
        {
            GoalCount = goal;
            GoalMonsterType = goalType;
        }

        public void CheckFinish(Monster monster)
        {
            if (GoalMonsterType == monster.Name)
            {
                ++HuntCount;

                if (GoalCount <= HuntCount)
                    CurrentState = QuestState.CanFinish;
            }
        }

        public override void PrintGoal()
        {
            Console.WriteLine($" - {GoalMonsterType} {GoalCount} 마리 처치 ({HuntCount} / {GoalCount})");
        }
    }
}

```
</details>

<details>
<summary>Levelup</summary>

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace TeamProject2
{
    internal class LevelupQuest : Quest
    {
        public int GoalLevel { get; private set; }

        public LevelupQuest(int index, string name, int goal, QuestState currentState, int rewardGold, List<KeyValuePair<ItemType, string>> rewardItemsInfo, string desc)
            : base(index, name, rewardGold, currentState, rewardItemsInfo, desc)
        {
            GoalLevel = goal;
        }

        public void CheckFinish(int playerLevel)
        {
            if (GoalLevel <= playerLevel)
                CurrentState = QuestState.CanFinish;
        }

        public override void PrintGoal()
        {
            Console.WriteLine($" - {GoalLevel} 레벨 달성");
        }
    }
}

```
</details>



# Shop
### ✅ 샵의 기능
- 기능설명칸입니다

### 💻 Shop Code
<details>
<summary>Shop</summary>

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace TeamProject2
{
    internal class Shop
    {
        public int Count { get; private set; }

        public List<BaseItem> SellItems { get; private set; } = null;

        Dictionary<string, int> itemDict = null;

        public bool Initialize()
        {
            SellItems = new List<BaseItem>();

            ItemManager itemManager = ItemManager.GetInstance();

            if (null == itemManager)
                return false;

            itemManager.AddItems(SellItems);

            Count = SellItems.Count;

            itemDict = new Dictionary<string, int>();

            foreach (BaseItem item in SellItems)
            {
                if (itemDict.ContainsKey(item.Name))
                    ++itemDict[item.Name];
                else
                    itemDict.Add(item.Name, 1);
            }

            return true;
        }

        public bool IsSell(int itemIndex)
        {
            if (0 == itemDict[SellItems[itemIndex].Name])
                return true;

            return false;
        }

        public void BuyItem(int itemIndex)
        {
            if (ItemType.Potion_HP > SellItems[itemIndex].Type)
                --itemDict[SellItems[itemIndex].Name];
        }

        public void SellItem(BaseItem item)
        {
            if (ItemType.Potion_HP > item.Type)
                itemDict[item.Name] = 1;
        }

        public void PrintItemList(bool isIndex = false)
        {
            int i = 1;

            foreach (BaseItem item in SellItems)
            {
                Console.Write(" - ");

                if (isIndex)
                {
                    Console.Write($"[{i}] ");
                    ++i;
                }

                item.PrintItemInfo();

                if (0 == itemDict[item.Name])
                    Console.WriteLine("|구매 완료");
                else
                    Console.WriteLine($"|{item.Gold, 7} G");
            }
        }
    }
}

```
</details>



# Skill
### ✅ 스킬의 기능
- 기능설명칸입니다

### 💻 Skill Code
<details>
<summary>Skill</summary>

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace TeamProject2
{
    enum SkillType
    {
        Single,
        Multi,
        Random,
        All
    }

    internal class Skill
    {
        public string Name { get; private set; }
        public int Cost { get; private set; }
        public string Desc { get; private set; }
        public int Level { get; private set; }
        public SkillType Type { get; private set; }
        public float MinScale { get; private set; }
        public float MaxScale { get; private set; }

        public int TargetCount { get; set; }
        public int AttackCount { get; private set; }

        List<int> skillDamages = null;

        Random rand = null;

        public Skill(string name, int cost, string desc, int level, SkillType type, float minScale, float maxScale, int targetCount, int attackCount)
        {
            Name = name;
            Cost = cost;
            Desc = desc;
            Level = level;
            Type = type;
            MinScale = minScale;
            MaxScale = maxScale;
            TargetCount = targetCount;
            AttackCount = attackCount;

            skillDamages = new List<int>();

            rand = new Random();
        }

        public Skill(Skill skill)
        {
            Name = skill.Name;
            Cost = skill.Cost;
            Desc = skill.Desc;
            Level = skill.Level;
            Type = skill.Type;
            MinScale = skill.MinScale;
            MaxScale = skill.MaxScale;
            TargetCount = skill.TargetCount;
            AttackCount = skill.AttackCount;

            skillDamages = new List<int>();

            rand = new Random();
        }

        public List<int> GetSkillDamages(float attack)
        {
            skillDamages.Clear();

            int skillDamage = 0;

            for (int i = 0; i < AttackCount; ++i)
            {
                if (MinScale == MaxScale)
                    skillDamage = (int)(attack * MinScale);
                else
                    skillDamage = rand.Next((int)Math.Ceiling(attack * MinScale), (int)Math.Ceiling(attack * MaxScale) + 1);

                skillDamages.Add(skillDamage);
            }

            return skillDamages;
        }

        public void PrintSkill()
        {
            Console.WriteLine($"{Name} - MP {Cost}");
            Console.WriteLine($"   설명 : {Desc}");
            Console.Write($"   효과 : 공격력 * ");

            if (MaxScale == MinScale)
                Console.Write($"{MinScale} 로 ");
            else
                Console.Write($"{MinScale} ~ {MaxScale} 로 ");

            if (1 < TargetCount)
                Console.Write($"{TargetCount}명의 적을 ");
            else if (1 == TargetCount)
                Console.Write("하나의 적을 ");
            else if (0 == TargetCount)
                Console.Write("모든 적을 ");

            switch (Type)
            {
                case SkillType.Single:
                case SkillType.All:
                    Console.WriteLine("공격합니다.");
                    break;
                case SkillType.Multi:
                    Console.WriteLine($"{AttackCount} 회 공격합니다.");
                    break;
                case SkillType.Random:
                    Console.WriteLine("랜덤으로 공격합니다.");
                    break;
            }
        }
    }
}

```
</details>

