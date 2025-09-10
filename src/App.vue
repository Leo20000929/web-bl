<template>
  <header class="hero">
    <div class="video-overlay"></div>
    <video autoplay muted loop id="hero-video">
      <source src="/1.mp4" type="video/mp4">
    </video>
    <div class="hero-content">
      <h1>无主之地</h1>
      <p>寻宝猎人的故事与世界</p>
      <div class="cta-buttons">
        <a href="#pagination-section" class="btn btn-primary">探索故事</a>
        <a href="https://space.bilibili.com/22865808?spm_id_from=333.1007.0.0" class="btn btn-secondary" target="_blank" rel="noopener noreferrer">联系我</a>
      </div>
    </div>
  </header>

  <main>
    <div class="main-background-image" :style="{ 'background-image': `url(${activeGame.backgroundImage})` }"></div>

    <div style="position: relative; z-index: 1;" id="pagination-section">
      <PaginationButtons 
        :games="games" 
        :activeGameId="activeGameId" 
        @select-game="activeGameId = $event"
      />
      <GameContent 
        v-for="game in games"
        :key="game.id"
        :game="game"
        v-show="activeGameId === game.id"
      />
    </div>
  </main>

  <footer>
    <p>&copy; 2025 无主之地粉丝网站. All Rights Reserved.</p>
  </footer>
</template>

<script setup>
import { ref, computed } from 'vue';
import PaginationButtons from './components/PaginationButtons.vue';
import GameContent from './components/GameContent.vue';

// 在这里定义所有游戏的内容
const gameContents = {
  bl1: `一.剧情详解

《无主之地1》（Borderlands）的剧情围绕着一个名为潘多拉（Pandora）的荒凉星球展开。这个星球上流传着一个传说：在很久以前，一个名为“秘藏”（The Vault）的外星宝库被封印在这里。据说，秘藏里充满了强大的外星科技和无尽的财富。

玩家扮演着一个被称为“寻宝猎人”（Vault Hunter）的角色，为了寻找秘藏而来到潘多拉。他们乘坐一艘名为“新避风港”（New Haven）的飞船降落在潘多拉的Fyrestone地区，但很快发现这里并非天堂。整个星球被匪徒、变异生物和敌对公司所占据，充满了危险。

游戏的主线剧情可以分为以下几个阶段：

1.初到潘多拉：玩家初到潘多拉时，会遇到小吵闹(Claptrap)。它会引导玩家完成一些基础任务，并最终将玩家介绍给守门人（Guardian）——一名神秘的女性，她是寻找秘藏的关键人物。

2.寻找秘藏钥匙：玩家需要找到四个秘藏钥匙碎片，这些碎片由潘多拉星球上的几个强大势力所持有。每当玩家获得一个碎片，都会更接近秘藏的真相。在寻找碎片的旅程中，玩家会遇到形形色色的人物，包括疯狂的科学家、叛变的雇佣兵**以及**强大的匪徒头目**。

3.  **最终之战**：当所有碎片集齐，玩家会发现秘藏并不是传说中那样美好的宝库。它实际上是一个巨大的**外星监狱**，封印着一个名为**毁灭者（The Destroyer）**的强大外星生物。这个生物被秘藏封印了数千年，一旦被释放，将对整个宇宙造成毁灭性的打击。

4.  **秘藏的真相**：游戏的最终目标不再是寻找财富，而是阻止毁灭者被释放。玩家必须击败释放毁灭者的幕后黑手，同时也要面对毁灭者本身。最终，玩家成功地将毁灭者击败，再次将其封印在秘藏之中。虽然秘藏里没有财富，但玩家们证明了自己是真正的英雄，拯救了潘多拉。

---
## 《无主之地1》主要角色介绍

游戏提供了四个可选角色，每个角色都有独特的技能和背景故事。

### 可玩角色（寻宝猎人）

* **Roland (罗兰)**：一位来自**深红之矛**（Crimson Lance）组织的**前士兵**。他的特殊技能是部署一个**自动炮塔**，可以自动攻击敌人并为队友提供弹药。他的背景故事暗示他曾被深红之矛背叛，因此来到潘多拉寻找新的生活。
* **Lilith (莉莉丝)**：一个拥有超能力的**女刺客**，被称为**“魔女”（Siren）**。她能够利用一种被称为“相位行走”（Phase-walk）的能力，进入另一个维度，隐身并快速移动，然后以强大的能量爆发攻击敌人。她是游戏中少数几个具有超自然力量的角色之一。
* **Mordecai (莫德凯)**：一个擅长使用狙击枪和手枪的**赏金猎人**。他的特殊技能是召唤他的宠物**血翼（Bloodwing）**，一只强大的鸟，可以攻击并削弱敌人。他的背景故事暗示他是一个孤独的流浪者，对他的宠物有着深厚的感情。
* **Brick (布里克)**：一个身材魁梧的**野蛮人**。他的特殊技能是进入“狂暴”（Berserk）状态，大幅提升近战伤害和生命恢复速度，从而成为一个强大的近战战士。他追求的是纯粹的破坏和力量。

### 非玩家角色（NPC）

* **Claptrap (吵闹鬼)**：一个喋喋不休的机器人，负责引导玩家。它在游戏中扮演着向导、任务发布者和喜剧角色。
* **Patricia Tannis (帕特里夏·坦尼斯)**：一位疯狂的**人类学家**，对秘藏和外星科技有着深入的研究。她住在**索尔特的悬崖**（Salt Flats），对人类社会漠不关心，只专注于她的研究。
* **Angel (天使)**：一个神秘的女性，通过全息影像与玩家交流，是玩家的**“向导”**。她为玩家提供任务和指引，但她的真实身份在游戏前期一直是个谜。
* **Crazy Earl (疯狂伯爵)**：一个隐居在**狂人小径**（Crazy Earl's Scrapyard）的商人，他只接受**伊瑞丁**（Eridium）作为交易货币。他是游戏中少数几个可以购买特殊装备的NPC。

---
## 游戏中的主要公司和组织

《无主之地1》的世界观中，许多强大的公司和组织控制着资源和科技，它们之间的关系错综复杂，充满了竞争与冲突。

* **Hyperion (海伯利安)**：一家强大的**武器制造公司**。在《无主之地1》中，他们的存在感还不是很强，但他们的机器人和科技已经开始渗透潘多拉。他们以生产高质量的武器和高科技装备而闻名，但在后续游戏中，他们会成为主要的**反派**势力。
* **Atlas (阿特拉斯)**：另一家强大的**武器制造公司**，在《无主之地1》中扮演着重要的角色。他们拥有强大的**深红之矛**（Crimson Lance）武装部队，负责在潘多拉上维护秩序和搜寻秘藏。然而，他们的领导者** Commandant Steele** 最终暴露了她对秘藏的贪婪。
* **Dahl (达尔)**：一家以**军事科技和武器**为主的公司，他们在潘多拉上留下了大量的废弃营地和科技。玩家在探索过程中会发现许多Dahl留下的科技，但这家公司在游戏剧情中已经衰落。
* **Jakobs (雅各布斯)**：一个以生产**传统西部风格**武器而闻名的公司。他们的武器以高伤害、高射速和传统的木质外观为特点。Jakobs公司在游戏中主要作为武器制造商存在，没有直接参与剧情。
* **Tediore (泰迪尔)**：一家以生产**廉价、一次性**武器为主的公司。他们的武器特点是当玩家**重新装弹**时，会把武器扔出去并引爆，造成额外的伤害。他们的武器被广泛地用于潘多拉上的匪徒和佣兵。
* **Maliwan (马利万)**：一家专注于**元素科技**的武器公司。他们的武器通常带有火焰、电击、腐蚀或爆炸等元素效果。
* **Vladof (弗拉多夫)**：一家以生产**高射速武器**闻名的公司，他们的武器设计灵感来自前苏联的枪械。
* **深红之矛 (Crimson Lance)**：**阿特拉斯公司**的精锐武装部队，由**Commandant Steele**领导。他们的目标是寻找秘藏，并阻止其他势力获得秘藏的力量。

---
在《无主之地1》中，这些公司和组织之间的关系主要围绕着**秘藏**展开。阿特拉斯公司通过深红之矛控制着潘多拉的大部分地区，并试图垄断秘藏的秘密。其他公司，如海伯利安，则在暗中观察并伺机而动。玩家的寻宝之旅，实际上是在这些势力之间寻找平衡，并最终揭示秘藏的真相。`,
  bl2: `无主之地2的故事发生在初代事件的五年之后。邪恶的企业家帅杰克（Handsome Jack）窃取了第一个宝库的力量，并自称为潘多拉星球的独裁统治者。
    你将扮演六名全新的寻宝猎人之一，与初代主角们组成的“猩红突击队”合作，共同对抗帅杰克和他的海德拉公司。游戏在继承前作优点的基础上，加入了更丰富的角色、更庞大的剧情和更加疯狂的武器。
    《无主之地2》被许多玩家认为是系列中最经典的一部，它塑造了许多令人难忘的角色，比如小缇娜、克莱普特拉普和魔女莉莉丝，将射击和角色扮演元素完美结合，带来了极高的重玩价值。`,
  blPre: `无主之地：前传（The Pre-Sequel!）是介于《无主之地1》和《无主之地2》之间的故事。
    游戏聚焦于《无主之地2》的超级反派帅杰克，讲述了他从一名普通的程序员，如何一步步走向疯狂，最终成为独裁者的起源故事。
    你将扮演帅杰克手下的四名雇佣兵，在潘多拉的月球——厄尔匹斯星（Elpis）上展开冒险。月球独特的低重力环境和全新的冰属性武器为游戏带来了新的玩法。
    你可以体验到零重力跳跃、空中滑行以及使用氧气包攻击敌人等新颖的机制。`,
  blTales: `无主之地：传说（Tales from the Borderlands）是一款由Telltale Games开发的章节式冒险游戏。
    游戏以潘多拉为背景，讲述了两个主角——理想主义的企业家里斯（Rhys）和狡猾的骗子菲欧娜（Fiona）的故事。
    他们因为一个巨大的谎言和对金钱的渴望而意外相遇，共同踏上了一场充满危险和爆笑的冒险之旅。
    这款游戏以其出色的剧情、深入的角色刻画和玩家选择对故事走向产生影响的特点而受到好评，是了解无主之地世界观和人物的绝佳方式。`,
  // ... 其他游戏的内容
};
const games = [
  { id: 'bl1', name: '无主之地 1', title: '无主之地 1', content: gameContents.bl1, backgroundImage: new URL('/1_-_BL3_VH.jpg', import.meta.url).href },
  { id: 'bl2', name: '无主之地 2', title: '无主之地 2', content: '...', backgroundImage: new URL('/Borderland4_TGAs_Screen_1.jpg', import.meta.url).href },
  { id: 'bl-pre', name: '无主之地: 前传', title: '无主之地: 前传', content: '...', backgroundImage: new URL('/BL4_Screenshot_Vehicles.jpg', import.meta.url).href },
  { id: 'bl-tales', name: '无主之地: 传说', title: '无主之地: 传说', content: '...', backgroundImage: new URL('/BL3_Claptrap.jpg', import.meta.url).href },
  { id: 'bl3', name: '无主之地 3', title: '无主之地 3', content: '...', backgroundImage: new URL('/BL3_Lilith.jpg', import.meta.url).href },
  { id: 'bl-new-tales', name: '新无主之地传说', title: '新无主之地传说', content: '...', backgroundImage: new URL('/World_-_Atlus_Ship.jpg', import.meta.url).href },
  { id: 'bl-wonderlands', name: '小缇娜的奇幻之旅', title: '小缇娜的奇幻之旅', content: '...', backgroundImage: new URL('/6_-_BL1_VH.jpg', import.meta.url).href },
  // { id: 'bl4', name: '无主之地 4', title: '无主之地 4', content: '...', backgroundImage: new URL('/', import.meta.url).href },

];

const activeGameId = ref('bl1');

const activeGame = computed(() => {
  return games.find(game => game.id === activeGameId.value);
});
</script>

<style scoped>
/* -------------------- 视频区 (Video Section) -------------------- */
.hero {
  position: relative;
  width: 100%;
  height: 100vh;
  overflow: hidden;
  display: flex;
  align-items: center;
  justify-content: center;
  text-align: center;
  color: #fff;
}

#hero-video {
  position: absolute;
  top: 50%;
  left: 50%;
  width: 100%;
  height: 100%;
  object-fit: cover;
  transform: translate(-50%, -50%);
  z-index: -2;
}

.video-overlay {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-color: rgba(0, 0, 0, 0.5);
  z-index: -1;
}

.hero-content {
  position: relative;
  z-index: 1;
  max-width: 800px;
  padding: 20px;
}

.hero-content h1 {
  font-size: 4rem;
  margin-bottom: 20px;
  color: #ff9900;
  text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.7);
  text-transform: uppercase;
  letter-spacing: 2px;
}

.hero-content p {
  font-size: 1.5rem;
  margin-bottom: 40px;
  line-height: 1.6;
  max-width: 600px;
  margin-left: auto;
  margin-right: auto;
}

.cta-buttons {
  margin-top: 30px;
}

.cta-buttons .btn {
  display: inline-block;
  padding: 15px 30px;
  margin: 0 15px;
  border-radius: 5px;
  text-decoration: none;
  font-weight: bold;
  font-size: 1.1rem;
  transition: all 0.3s ease;
  text-transform: uppercase;
  letter-spacing: 1px;
}

.btn-primary {
  background-color: #ff9900;
  color: #1a1a1a;
  border: 2px solid #ff9900;
}

.btn-primary:hover {
  background-color: transparent;
  color: #ff9900;
  border-color: #ff9900;
}

.btn-secondary {
  background-color: transparent;
  color: #e0e0e0;
  border: 2px solid #e0e0e0;
}

.btn-secondary:hover {
  background-color: #e0e0e0;
  color: #1a1a1a;
  border-color: #e0e0e0;
}

/* -------------------- Main 内容区样式 -------------------- */
main {
  position: relative;
  padding: 5px 5%;
  max-width: 1200px;
  margin: 0 auto;
  z-index: 0;
  background-color: transparent;
  min-height: 600px;
}

.main-background-image {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-size: cover;
  background-position: center center;
  background-repeat: no-repeat;
  z-index: -1;
  opacity: 0.6;
  transition: background-image 0.5s ease-in-out;
}

.pagination-buttons {
  background-color: rgba(26, 26, 26, 0.85);
  color: #e0e0e0;
  padding: 20px;
  margin-bottom: 20px;
  border-radius: 8px;
  position: relative;
  z-index: 1;
}

.game-content {
  background: linear-gradient(rgba(0, 0, 0, 0.7), rgba(0, 0, 0, 0.7)),
              url('图片路径');
  color: #e0e0e0;
  padding: 20px 40px;
  border-radius: 8px;
  position: relative;
  z-index: 1;
  background-size: cover;
  background-position: center;
  transition: background 0.5s ease-in-out;
}

/* -------------------- 页脚 (Footer) -------------------- */
footer {
  text-align: center;
  padding: 20px;
  background-color: #111;
  color: #888;
}
</style>

<style>
html {
  scroll-behavior: smooth;
}
</style>