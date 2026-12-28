<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>TilesBetav1.0.2</title>
    <style>
        #Enemy{
            width : 40px ;
            height : 40px ;
            background-color : 'red';
            border-color : black;
            border: 5px;
        }
        .Tile{
            width : 45px ;
            height : 45px ;
            background-color : rgba(0, 255, 0, 0.1);
            border-color : black;
            border: 5px;
        }
        #Player{
            position: absolute;
            left: 120px;
            top: 120px;
            width: 40px;
            height: 40px;
            background-color: blue;
            border-color: black;
            display: block;
        }
        .range_tile{
          width : 45px ;
          height : 45px ;
          background-color : rgba(255, 0, 0, 0.1);
          border-color : black;
          border: 5px;
        }
        .GameButton{
          position: fixed;
          bottom: 20px;
          z-index: 10;
          padding: 12px 22px;
          font-size: 18px;
          font-weight: bold;
          color: white;
          background-color: #333;
          border: 2px solid black;
          border-radius: 8px;
          cursor: pointer;
        }
        .GameButton:hover{
          background-color: #555;
        }
        #EndTurnBtn{
          right: 20px;
        }
        #InventoryBtn{
          left: 20px;
        }

        /* Black overlay between the game and the inventory */
        #InventoryDim{
          display: none;
          position: fixed;
          top: 0;
          left: 0;
          width: 100%;
          height: 100%;
          background-color: rgba(0, 0, 0, 0.7);
          z-index: 20;
        }
        #InventoryPanel, #CraftingPanel, #FurnacePanel, #SpellsPanel, #EnchantPanel, #ArcanePanel, #MenuPanel{
          display: none;
          position: fixed;
          top: 50%;
          left: 50%;
          transform: translate(-50%, -50%);
          width: 85vw;
          height: 85vh;
          box-sizing: border-box;
          padding: 20px;
          background-color: #2b2b2b;
          color: white;
          border: 4px solid black;
          border-radius: 12px;
          z-index: 21;
          overflow: auto;
        }
        #InventoryPanel h2, #CraftingPanel h2, #FurnacePanel h2, #SpellsPanel h2, #EnchantPanel h2, #ArcanePanel h2, #MenuPanel h2{
          margin: 0 0 15px 0;
        }
        #InventoryClose, #CraftingClose, #FurnaceClose, #SpellsClose, #EnchantClose, #ArcaneClose, #MenuClose{
          position: absolute;
          top: 15px;
          right: 15px;
          padding: 6px 14px;
          font-size: 16px;
          cursor: pointer;
        }
        #InventoryGrid{
          display: grid;
          grid-template-columns: repeat(auto-fill, 70px);
          gap: 8px;
        }
        .InventorySlot{
          overflow: hidden;
          word-break: break-word;
          line-height: 1.1;
          cursor: pointer;
          display: flex;
          flex-direction: column;
          align-items: center;
          justify-content: center;
          font-size: 13px;
          text-align: center;
          width: 70px;
          height: 70px;
          background-color: #444;
          border: 2px solid #111;
          border-radius: 6px;
        }
        #CraftingBtn{
          position: absolute;
          top: 15px;
          right: 95px;
          padding: 6px 14px;
          font-size: 16px;
          cursor: pointer;
        }
        #EquippedBar{
          display: flex;
          flex-wrap: wrap;
          gap: 15px;
          margin-bottom: 15px;
        }
        .EquipSlot{
          padding: 8px 12px;
          background-color: #3a3a3a;
          border-radius: 6px;
        }
        .EquipSlot button, #ItemDetails button{
          margin-left: 8px;
          padding: 4px 12px;
          cursor: pointer;
        }
        .InventorySlot.selected{
          border-color: orange;
        }
        #ItemDetails{
          margin-top: 20px;
          padding: 12px;
          min-height: 50px;
          background-color: #3a3a3a;
          border-radius: 6px;
        }
        #UndoBtn{
          right: 150px;
        }
        #EffectsBar{
          margin-bottom: 15px;
        }
        .EffectRow{
          padding: 8px 12px;
          margin-top: 6px;
          background-color: #3a3a3a;
          border-radius: 6px;
        }
        #SpellsBtn{
          left: 20px;
          bottom: 80px;
        }
        #CancelBtn{
          display: none; /* only shown while placing a building or aiming a spell */
          right: 20px;
          bottom: 80px;
          background-color: #8a2b2b;
        }
        #CancelBtn:hover{
          background-color: #b03a3a;
        }
        #MenuBtn{
          top: 10px;
          right: 10px;
          bottom: auto;
          padding: 8px 16px;
          font-size: 16px;
        }
        #MenuPanel{
          width: 420px;
          height: auto;
          max-width: 92vw;
        }
        #MenuContent button{
          display: block;
          margin-bottom: 10px;
        }
        /* Full-screen title / game over screen */
        #EndScreen{
          display: none;
          position: fixed;
          top: 0;
          left: 0;
          width: 100%;
          height: 100%;
          z-index: 50;
          background-color: rgba(0, 0, 0, 0.88);
          color: white;
          align-items: center;
          justify-content: center;
          text-align: center;
        }
        #EndBox{
          max-width: 480px;
          width: 90%;
          box-sizing: border-box;
          padding: 30px;
          background-color: #2b2b2b;
          border: 4px solid black;
          border-radius: 12px;
        }
        #EndBox h1{
          margin: 0 0 10px 0;
          font-size: 40px;
        }
        #EndStats{
          margin: 15px 0;
          padding: 12px;
          background-color: #3a3a3a;
          border-radius: 6px;
          line-height: 1.6;
        }
        #EndButtons button{
          display: block;
          width: 100%;
          margin-top: 10px;
          padding: 12px 24px;
          font-size: 18px;
          font-weight: bold;
          color: white;
          background-color: #444;
          border: 2px solid black;
          border-radius: 8px;
          cursor: pointer;
        }
        #EndButtons button:hover:enabled{
          background-color: #666;
        }
        #EndButtons button:disabled{
          opacity: 0.4;
          cursor: default;
        }
        #FurnaceContent button, #SpellsContent button, #EnchantContent button, #ArcaneContent button, #MenuContent button{
          margin-right: 8px;
          padding: 8px 16px;
          font-size: 16px;
          cursor: pointer;
        }
        #CraftItems{
          display: flex;
          flex-wrap: wrap;
          gap: 8px;
          margin-bottom: 15px;
        }
        .CraftItem{
          width: 80px;
          height: 70px;
          display: flex;
          flex-direction: column;
          align-items: center;
          justify-content: center;
          font-size: 13px;
          background-color: #444;
          border: 2px solid #111;
          border-radius: 6px;
          cursor: pointer;
        }
        .CraftItem.selected{
          border-color: orange;
          background-color: #66532a;
        }
        .CraftRecipe{
          display: flex;
          justify-content: space-between;
          align-items: center;
          gap: 15px;
          padding: 10px;
          margin-bottom: 8px;
          background-color: #3a3a3a;
          border-radius: 6px;
        }
        .CraftRecipe button{
          padding: 6px 16px;
          font-size: 15px;
          cursor: pointer;
        }
@media (max-width: 600px), (pointer: coarse) and (max-height: 600px) {
  .GameButton {
  bottom: 10px;
  padding: 8.4px 15.4px;
  font-size: 18.2px;
  border-width: 1.4px;
  border-radius: 8.4px;
}

#InventoryBtn { left: 10px; }
#EndTurnBtn   { right: 10px; }
#UndoBtn      { right: 118px; }
#SpellsBtn    { left: 10px; bottom: 60px; }
#CancelBtn    { right: 10px; bottom: 60px; }
  

  #InventoryPanel, #CraftingPanel, #FurnacePanel, #SpellsPanel, #EnchantPanel, #ArcanePanel {
    width: 94vw;
    height: 90vh;
    padding: 12px;
  }
  #InventoryPanel h2, #CraftingPanel h2, #FurnacePanel h2, #SpellsPanel h2, #EnchantPanel h2, #ArcanePanel h2 { font-size: 18px; margin-bottom: 8px; }
  #InventoryClose, #CraftingClose, #FurnaceClose, #SpellsClose, #EnchantClose, #ArcaneClose {
    top: 10px; right: 10px;
    padding: 4px 10px; font-size: 13px;
  }
  #CraftingBtn {
    top: 10px; right: 70px;
    padding: 4px 10px; font-size: 13px;
  }
  #InventoryGrid { grid-template-columns: repeat(auto-fill, 56px); gap: 6px; }
  .InventorySlot { width: 56px; height: 56px; font-size: 11px; }
  .CraftItem { width: 64px; height: 56px; font-size: 11px; }
  .CraftRecipe { font-size: 13px; padding: 8px; }
  .CraftRecipe button { padding: 4px 10px; font-size: 13px; }
  .EquipSlot { font-size: 13px; padding: 6px 8px; }
}
        body{
          margin: 0;
          overflow: hidden;
        }
        canvas{
          display: block;
        }
    </style>
</head>
<body>
  <canvas id="mycanvas"></canvas>
  <div id="Player"></div>

  <button id="InventoryBtn" class="GameButton">Inventory</button>
  <button id="UndoBtn" class="GameButton">Undo</button>
  <button id="EndTurnBtn" class="GameButton">End Turn</button>
  <button id="SpellsBtn" class="GameButton">Abilities</button>
  <button id="CancelBtn" class="GameButton">Cancel</button>
  <button id="MenuBtn" class="GameButton">Menu</button>

  <div id="InventoryDim"></div>
  <div id="InventoryPanel">
    <h2>Inventory</h2>
    <button id="InventoryClose">Close</button>
    <button id="CraftingBtn">Crafting</button>
    <div id="EquippedBar"></div>
    <div id="EffectsBar"></div>
    <div id="InventoryGrid"></div>
    <div id="ItemDetails"></div>
  </div>

  <div id="FurnacePanel">
    <h2 id="MachineTitle">Furnace</h2>
    <button id="FurnaceClose">Close</button>
    <p id="MachineInfo">Smelting costs 1 Item you want to smelt + 1 fuel and takes 1 turn.</p>
    <div id="FurnaceContent"></div>
  </div>

  <div id="SpellsPanel">
    <h2>Spells &amp; Abilities</h2>
    <button id="SpellsClose">Close</button>
    <p id="SpellsInfo"></p>
    <div id="SpellsContent"></div>
  </div>

  <div id="EnchantPanel">
    <h2>Enchanting Table</h2>
    <button id="EnchantClose">Close</button>
    <p>Enchant tools, weapons and armor from your inventory (unequip them first). Each enchant is a random pick from the list shown, and an item can hold up to <span id="MaxEnchantsText">4</span> enchants. It uses up Mana Stones plus the materials the item was crafted from (not Sticks), and the cost multiplies by <span id="EnchantGrowthText">3</span> with every enchant the item already has.</p>
    <div id="EnchantContent"></div>
  </div>

  <div id="ArcanePanel">
    <h2>Arcane Table</h2>
    <button id="ArcaneClose">Close</button>
    <p>Spend Mana Stones to unlock new spells and to upgrade the spells you know (up to level <span id="MaxSpellLevelText">8</span>). Every upgrade costs <span id="SpellGrowthText">2</span> times more than the one before. You cast unlocked spells with a Spell Book as your weapon.</p>
    <div id="ArcaneContent"></div>
  </div>

  <div id="MenuPanel">
    <h2>Menu</h2>
    <button id="MenuClose">Close</button>
    <div id="MenuContent"></div>
  </div>

  <div id="CraftingPanel">
    <h2>Crafting</h2>
    <button id="CraftingClose">Back</button>
    <p>Click the resources you want to use:</p>
    <div id="CraftItems"></div>
    <h3>Recipes</h3>
    <div id="CraftRecipes"></div>
  </div>

  <div id="EndScreen">
    <div id="EndBox">
      <h1 id="EndTitle"></h1>
      <p id="EndText"></p>
      <div id="EndStats"></div>
      <div id="EndButtons"></div>
    </div>
  </div>

  <script>
    let Rawdmg = 0; // raw damage before defense is applied
    let healcd = 0; // cooldown for healing, in hours
    let SpellSickness = 0; // sickness from casting spells, in hours
    let tileSize = 50;
    let PlayerMoving = false;
    let PlayerX = 100;
    let PlayerY = 100;
    const baseMaxStamina = 3;
    let maxStamina = baseMaxStamina; // + equipment (Boots...), recalculated in renderInventory
    let stamina = maxStamina;
    let mana = 0;            // spell energy. Capacity comes from Mage armor
    let casting = null;      // name of the targeted spell being aimed, or null
    let spellLevels = { manaBolt: 1, mend: 1, cleanse: 1 }; // spell -> level. Missing = still locked (buy it at an Arcane Table)
    let shotsThisTurn = 0;   // bow shots fired this turn (Ranger / Stalker sets make the first ones free)
    let effects = [];        // active effects on the player: { type, level, turns }
    let minedThisTurn = false; // for the Momentum enchant (first chop/mine each turn)
    let screenMode = 'title';  // 'title', 'playing' or 'gameover': anything but 'playing' blocks the game
    let killCount = 0;         // enemies defeated this run (shown on the end screens)
    let lastHitBy = [];        // what hurt you last (shown on the game over screen)
    let saveWarned = false;    // the "couldn't save" warning is only shown once, not every turn
    let slimeKills = 0;        // slimes defeated since the last Slime King (200 summons him)
    let otherKills = 0;        // non-slime enemies defeated since the last Dracula (200 summons him)
    let defeatedBosses = {};
    let wingUsed = false;      // Wing Dive can be used once per turn
    let inEnemyPhase = false;  // true while the enemies act (bosses never appear in the middle of it)
    let enchantRolls = {};   // item name -> the enchant it will get next (random, but fixed so Undo can't re-roll it)
    const manaRegen = 1;     // mana regained at the end of every turn

    // --- Terrain mining settings ---
    // Add more terrain types here (e.g. rock) to make them minable too.
    // item: what you get, amount: how many, cost: stamina used, becomes: terrain left behind
    let terrainResources = {
      forest: { item: "Wood", amount: 1, cost: 3, becomes: "plain", bonuses: [ { item: "Apple", chance: 0.25 } ] },
      rock:   { item: "Stone", amount: 1, cost: 4, becomes: "plain", bonuses: [ { item: "Iron Ore", chance: 0.20 }, { item: "Mana Stone", chance: 0.10 } ] },
    };
    let inventory = { }; // item name -> count

    // --- Item settings ---
    // Items not listed here are plain crafting materials.
    // consumable: "Use" it for an effect. equipment: "Equip" it into a slot.
    let itemData = {
      "Blood Chalice": { type: "consumable", summon: "dracula", summonMessage: "Dracula smells the blood...", description: "Consumable: summons Dracula." },
      "Tymcio's Idol": { type: "consumable", summon: "Tymcio", summonMessage: "Tymcio has arrived.", description: "Consumable: summons Tymcio. Good luck." },
      "Apple":        { type: "consumable", staminaRestore: 1, description: "Restores 1 stamina." },
      "Wooden Axe":   { type: "equipment", slot: "tool", mineDiscount: 1, description: "Tool: chopping and mining cost 1 less stamina (minimum 1)." },
      "Stone Axe":    { type: "equipment", slot: "tool", mineDiscount: 2, yieldBonus: 1, description: "Tool: chopping and mining cost 2 less stamina (minimum 1) and give +1 resource." },
      "Wooden Sword": { type: "equipment", slot: "weapon", damage: 2, description: "Weapon: deals 2 damage." },
      "Stone Sword":  { type: "equipment", slot: "weapon", damage: 3, description: "Weapon: deals 3 damage." },
      "Iron Axe":     { type: "equipment", slot: "tool", mineDiscount: 3, yieldBonus: 2, description: "Tool: chopping and mining cost 3 less stamina (minimum 1) and give +2 resources." },
      "Iron Sword":   { type: "equipment", slot: "weapon", damage: 4, description: "Weapon: deals 4 damage." },
      // type "armor": defense is subtracted from the total damage enemies deal to you each turn
      "Iron Helmet":     { type: "armor", set: "iron", slot: "head", defense: 2, description: "Armor: blocks 2 damage from enemy attacks each turn." },
      "Iron Chestplate": { type: "armor", set: "iron", slot: "body", defense: 3, description: "Armor: blocks 3 damage from enemy attacks each turn." },
      "Iron Boots":      { type: "armor", set: "iron", slot: "feet", defense: 2, description: "Armor: blocks 2 damage from enemy attacks each turn." },
      "Gel Salve":    { type: "consumable", hpRestore: 2, description: "Restores 2 HP." },
      "Bow":          { type: "equipment", slot: "weapon", damage: 2, range: 4, ammo: ["Iron Arrow", "Arrow"], description: "Weapon: shoots enemies up to 4 tiles away for 2 base damage plus the arrow's damage. Uses 1 arrow per shot (Iron Arrows first). Without arrows you fight with your fists." },
      "Bone Bow":      { type: "equipment", slot: "weapon", damage: 2, range: 4,vampiric: 1, ammo: ["Iron Arrow", "Arrow"], description: "Weapon: shoots enemies up to 4 tiles away for 2 base damage plus the arrow's damage. Uses 1 arrow per shot. Without arrows you fight with your fists." },
      "Arrow":        { description: "Ammo for the Bow. Adds 1 damage to a shot.", damage: 1 },
      "Iron Arrow":   { description: "Ammo for the Bow. Adds 2 damage to a shot. Used before normal Arrows.", damage: 2 },
      "Iron Ore":     { description: "Smelt it in a Furnace with a Plank to get an Iron Ingot." },
      "Iron Ingot":   { description: "Smelted iron." },
      "Furnace":      { type: "placeable", build: "furnace", hp: 8, pathValue: 0, placeCost: 1, description: "Placeable. Click it when you stand next to it to smelt items. It has 8 HP and blocks enemies like a crate." },
      "Wooden Crate": { type: "placeable", hp: 5, pathValue: 0, placeCost: 1, description: "Placeable. Blocks enemies. It has 5 HP, so they have to break it to get through." },
      "Reinforced Crate": { type: "placeable", hp: 10, pathValue: 0, placeCost: 1, description: "Placeable. A tougher crate with 10 HP." },
      "Tymcio's Heart": { description: "It's priceless" },
      "Mana Stone":   { description: "A crystal humming with magic. Used for the Spell Book, Mage armor and enchanting." },
      "Leather":      { description: "Tough wolf hide. Used for Mage armor." },
      // spellbook: true = while it is your equipped weapon the Spells button shows up (or press M)
      "Spell Book":   { type: "equipment", slot: "weapon", spellbook: true, damage: 1, description: "Weapon: while equipped you can cast spells with mana (Spells button or M). Hits for 1 damage in melee. You still need Mage armor for mana capacity. You start with Mana Bolt, Mend and Cleanse; unlock more at an Arcane Table." },
      "Arcane Staff": { type: "equipment", slot: "weapon", spellbook: true, damage: 2,range: 3, spellPower: 2,mana: 5, description: "Weapon: while equipped you can cast spells with mana (Spells button or M). Hits for 2 damage in melee. You still need Mage armor for mana capacity. You start with Mana Bolt, Mend and Cleanse; unlock more at an Arcane Table." },
      // armor with "mana" adds mana capacity, "spellPower" adds damage to damage spells
      "Mage Hood":    { type: "armor", set: "mage", slot: "head", mana: 3, spellPower: 1,defense: 1, description: "Armor: +3 mana capacity and +1 spell power, and blocks 1 damage. " },
      "Mage Robe":    { type: "armor", set: "mage", slot: "body", mana: 5, spellPower: 1,defense: 1, description: "Armor: +5 mana capacity and +1 spell power, and blocks 1 damage. " },
      "Mage Boots":   { type: "armor", set: "mage", slot: "feet", mana: 2, spellPower: 1,defense: 1, description: "Armor: +2 mana capacity and +1 spell power, and blocks 1 damage. " },
      "Arcane Hood":  { type: "armor", set: "arcane", slot: "head", mana: 5, spellPower: 2,defense: 1, description: "Armor: +5 mana capacity and +2 spell power, and blocks 1 damage. " },
      "Arcane Robe":  { type: "armor", set: "arcane", slot: "body", mana: 8, spellPower: 2,defense: 1, description: "Armor: +8 mana capacity and +2 spell power, and blocks 1 damage. " },
      "Arcane Boots": { type: "armor", set: "arcane", slot: "feet", mana: 4, spellPower: 2,defense: 1, description: "Armor: +4 mana capacity and +2 spell power, and blocks 1 damage. " },
      // staminaBonus adds to your max stamina
      "Boots of Swiftness": { type: "armor", slot: "feet", staminaBonus: 1, description: "Armor: +1 max stamina. Gives no defense." },
      "Burnt Bone":   { description: "A bone charred in a Furnace. Its useless, as far as ur concerned. " },
      "Diamond":      { description: "Pressed from burnt bones. Used to craft diamond gear." },
      "Diamond Axe":  { type: "equipment", slot: "tool", mineDiscount: 3, yieldBonus: 3, description: "Tool: chopping and mining cost 3 less stamina (minimum 1) and give +3 resources." },
      "Diamond Sword": { type: "equipment", slot: "weapon", damage: 6, description: "Weapon: deals 6 damage." },
      "Diamond Helmet": { type: "armor", set: "diamond", slot: "head", defense: 3, description: "Armor: blocks 3 damage from enemy attacks each turn." },
      "Diamond Chestplate": { type: "armor", set: "diamond", slot: "body", defense: 4, description: "Armor: blocks 4 damage from enemy attacks each turn." },
      // Ranger set: bowRange adds to your bow's range, bowDamage to its damage. Wearing all 3 pieces gives the set bonus.
      "Ranger Hood":  { type: "armor", slot: "head", defense: 1, bowRange: 1, set: "ranger", description: "Armor: blocks 1 damage and gives your bow +1 range." },
      "Ranger Tunic": { type: "armor", slot: "body", defense: 2, bowDamage: 1, set: "ranger", description: "Armor: blocks 2 damage and gives your bow +1 damage." },
      "Ranger Boots": { type: "armor", slot: "feet", defense: 1, set: "ranger", description: "Armor: blocks 1 damage." },
      "Diamond Boots": { type: "armor", slot: "feet", set: "diamond", defense: 3, description: "Armor: blocks 3 damage from enemy attacks each turn." },
      // Stalker set = tier 2 of the Ranger set (more defense, range and bow damage)
      "Stalker Hood":  { type: "armor", slot: "head", set: "stalker", defense: 2, bowDamage: 1, description: "Armor: blocks 2 damage and gives your bow +1 range." },
      "Stalker Tunic": { type: "armor", slot: "body", set: "stalker", defense: 3, bowRange: 1, description: "Armor: blocks 3 damage and gives your bow +1 damage." },
      "Stalker Boots": { type: "armor", slot: "feet", set: "stalker", defense: 2, staminaBonus: 1, description: "Armor: blocks 2 damage and gives +1 max stamina (from your next turn)." },
      "Pressurizer":  { type: "placeable", build: "pressurizer", hp: 10, pathValue: 0, placeCost: 1, description: "Placeable. It has 10 HP and blocks enemies like a crate." },
      "Arcane Table": { type: "placeable", build: "arcanetable", hp: 6, pathValue: 0, placeCost: 1, description: "Placeable. Unlock and upgrade spells with Mana Stones. It has 6 HP and blocks enemies like a crate." },
      // summon: using this item spawns that mob next to you (only one at a time). It is the ONLY way a Giant appears.
      "Giant Horn":   { type: "consumable", summon: "giant", description: "Consumable: blow it to summon a Giant 3 or more tiles away. It is 2x2 tiles, has lots of HP and tramples everything in its way. Only one Giant at a time." },
      "Giant Core":   { description: "The heart of a Giant." },
      "Titan Chestplate": { type: "armor", slot: "body", defense: 3, maxHpBonus: 16, description: "" },
      // --- Bats, Boar, Slime King, Dracula ---
      "Bat Wing":     { description: "A leathery wing from a bat. Used to craft Bat Wings and the blood weapons." },
      "Bat Wings":    { type: "armor", slot: "back", wings: true, defense: 1, staminaBonus: 1, maxHpBonus: -2, description: "Back slot: +1 stamina and +1 defense, but -2 max HP. Adds Wing Dive to the Abilities menu: pay 2 HP for +1 stamina, once per turn." },
      "Gel Crown":    { type: "consumable", summon: "slimeKing", summonMessage: "The Slime King rises from the goo!", description: "Consumable: summons the Slime King. The lord of all slimes!" },
      "Slime Core":   { boss: true, description: "The core of the Slime King. Used to craft Slime armor: the more Slime Gel you put in, the stronger it gets (no limit)." },
      "Vampire Fang": { boss: true, description: "Dracula's fang. Used to craft the Blood Bow and the Blood Blade." },
      "Blood Bow":    { type: "equipment", slot: "weapon", blood: "bow", damage: 3, range: 4, bleed: 1, bleedTurns: 3, lifesteal: 1, ammo: ["Iron Arrow", "Arrow"], description: "Weapon: a bow whose arrows make enemies bleed (1 damage per turn for 3 turns) and heal you for 1 HP per hit. Adds Blood arts to the Abilities menu: they cost HP." },
      "Blood Blade":  { type: "equipment", slot: "weapon", blood: "blade", damage: 6, lifesteal: 3, description: "Weapon: deals 6 damage and heals you for 3 HP per hit. Adds Blood arts to the Abilities menu: they cost HP." },
      "Enchanting Table": { type: "placeable", build: "enchanter", hp: 6, pathValue: 0, placeCost: 1, description: "Placeable: click it when you stand next to it to enchant tools, weapons and armor. It has 6 HP and blocks enemies like a crate." },
    };
    // Set bonuses: wearing `pieces` items with the same `set` tag
    // Each armor set has 3 pieces (helmet/hood, body, boots). Wearing all of them turns its bonus on.
    // stats: added to your totals just like gear stats (defense, maxHpBonus, manaRegen, spellPower, spellThrift, bowRange...).
    // freeShots: how many bow shots each turn cost no stamina.
    const setBonuses = {
      iron:    { pieces: 2, name: "Ironclad",       text: "+4 max HP and +1 defense", stats: { maxHpBonus: 4, defense: 1 } },
      diamond: { pieces: 2, name: "Diamond Skin",   text: "+2 defense, and effects on you (Drain, Bleed...) last 1 turn shorter", stats: { defense: 2, resolve: 1 } },
      mage:    { pieces: 2, name: "Arcane Flow",    text: "+1 mana regeneration per turn and +1 spell power", stats: { manaRegen: 1, spellPower: 1 } },
      arcane:  { pieces: 2, name: "Archmage",       text: "+2 mana regeneration per turn, +2 spell power, and spells cost 1 less mana (minimum 1)", stats: { manaRegen: 2, spellPower: 2, spellThrift: 1 } },
      ranger:  { pieces: 2, name: "Ranger's Focus", text: "your first bow shot each turn costs no stamina", stats: { bowRange: 1 } },
      stalker: { pieces: 2, name: "Apex Hunter",    text: "your first 2 bow shots each turn cost no stamina, and +1 bow range", freeShots: 1, stats: { bowRange: 1 } },
    };
    // Slime armor: crafted from 1 Slime Core + as much Slime Gel as you like. The stats grow with the gel and never cap.
    const slimeArmorMinGel = 10;
    const slimeArmor = {
      "Slime Helmet":     { slot: "head", stats: n => ({ bowRange: Math.floor(n / 50) }),                         text: n => `+${Math.floor(n / 50)} bow range (1 per 50 gel)` },
      "Slime Chestplate": { slot: "body", stats: n => ({ defense: Math.floor(n / 40) }),                            text: n => `blocks ${Math.floor(n / 40)} damage (1 per 40 gel)` },
      "Slime Boots":      { slot: "feet", stats: n => ({ mana: Math.floor(n / 10), manaRegen: Math.floor(n / 100) }),  text: n => `+${Math.floor(n / 10)} max mana (1 per 10 gel) and +${Math.floor(n / 100)} mana regeneration (1 per 100 gel)` },
    };
    function makeSlimeArmor(base, gel) {
      const def = slimeArmor[base];
      const name = `${base} (${gel} gel)`;
      if (!itemData[name]) itemData[name] = { type: 'armor', slot: def.slot, ...def.stats(gel), gen: { kind: 'slime', base, gel }, description: `Slime armor made with ${gel} Slime Gel: ${def.text(gel)}.` };
      return name;
    }
    const treeHp = 3;          // damage a tree takes before a Boar knocks it down
    const bossKillGoal = 200;  // 200 slime kills summon the Slime King, 200 other kills summon Dracula
    let equipped = { tool: null, weapon: null, head: null, body: null, feet: null, back: null }; // slot -> item name

    // --- Clock: one turn = one hour ---
    let hour = 8;  // 0-23
    let day = 1;
    // How dark the screen gets each hour (0 = bright, 1 = pitch black)
    const darknessByHour = [0.6,0.6,0.6,0.6,0.6,0.45,0.25,0.1, 0,0,0,0,0,0,0,0,0, 0.1,0.25,0.4,0.5,0.55,0.6,0.6];
    let displayDarkness = darknessByHour[hour];

    // --- Player health + mobs ---
    const baseMaxHP = 10;
    let maxHP = baseMaxHP;           // + equipment (Vitality enchant), recalculated in renderInventory
    let hp = maxHP;
    let mobs = []; // { type, gx, gy, hp } (grid coordinates)
    // Mobs get stronger every night. Each stat grows by (rate x nights since night 1), rounded down,
    // and is fixed when the mob spawns. Every type grows in the way that fits its role, so they stay different:
    //   slime    = tank + healer: hp and healing grow fast, damage barely. A bigger swarm of weak hits.
    //   spider   = hard hitter: damage grows fastest, hp moderately; its Drain effect gets stronger.
    //   skeleton = sniper: hp, damage and range creep up; stamina barely.
    //   wolf     = runner: stamina (its speed and number of bites) grows FAST, damage and hp stay low.
    //   giant    = boss: a huge pile of hp, damage and stamina move slowly.
    // scaling: { hp, damage, stamina, heal, range } = gained per night. heal (slime) stops at maxHeal, range (skeleton) at maxRange.
    // A mob attacks (stamina / attackCost) times per turn, so +1 stamina is worth more for cheap attackers (attackCost 1)
    // than for the wolf (attackCost 2: it needs +2 stamina for one more bite). That is why the wolf's rate is the highest.
    // effect: applied to the player when this mob hurts them (level grows by levelPerNight, up to maxLevel).
    const mobTypes = {
      slime: {
        hp: 2, damage: 1,
        stamina: 2,        // stamina refilled every turn
        moveCost: 1,       // per tile walked
        attackCost: 1,     // per attack (also used to break crates)
        healCost: 1,       // to heal while it feels safe
        heal: 1,  
        defense: 1,         // HP restored by a heal
        maxDefense: 1,    // maximum defense value
        safeDistance: 3,
        range: 1,           // how close it has to be to attack the player
        drops: [ { item: "Slime Gel", chance: 1, min: 1, max: 2 }, { item: "Mana Stone", chance: 0.06, min: 1, max: 1 } ],
        scaling: { hp: 0.9, damage: 0.04, stamina: 0.07, heal: 0.12, defense: 0.1 },
        maxHeal: 20, // heal grows slowly and stops here
      },
      spider: {
        hp: 6, damage: 2,
        stamina: 3,
        moveCost: 1,
        attackCost: 1,
        healCost: 0, // spiders don't heal
        heal: 0,
        range: 1,
        safeDistance: 6,
        drops: [ { item: "Spider Silk", chance: 0.8, min: 1, max: 2 }, { item: "Mana Stone", chance: 0.06, min: 1, max: 1 } ],
        scaling: { hp: 0.7, damage: 0.10, stamina: 0.04 },
        effect: { type: "drain", level: 1, levelPerNight: 0.12, maxLevel: 3, duration: 3 },
      },
      skeleton: {
        hp: 4, damage: 2,
        stamina: 3,
        moveCost: 1,
        attackCost: 1,
        healCost: 0, // skeletons don't heal
        heal: 0,
        range: 2,
        safeDistance: 6,
        drops: [ { item: "Bone", chance: 1, min: 1, max: 2 }, { item: "Mana Stone", chance: 0.06, min: 1, max: 1 } ],
        scaling: { hp: 0.6, damage: 0.08, stamina: 0.04, range: 0.06 },
        maxRange: 4, // range grows slowly and stops here (same as the Bow)
      },
      wolf: {
        hp: 5, damage: 2,
        stamina: 7,        // lots of stamina: runs you down fast...
        moveCost: 1,
        attackCost: 2,     // ...but every bite costs 2, so it bites about half as often as it could move
        healCost: 0,       // wolves don't heal
        heal: 0,
        range: 1,
        safeDistance: 6,
        drops: [ { item: "Leather", chance: 1, min: 1, max: 2 }, { item: "Mana Stone", chance: 0.06, min: 1, max: 1 } ],
        scaling: { hp: 0.5, damage: 0.05, stamina: 0.14 },
        effect: { type: "bleed", level: 1, levelPerNight: 0.06, maxLevel: 2, duration: 2 },
      },
      bat: {
        name: "Bat",
        hp: 2, damage: 1,
        flying: true,      // hovers over trees, rocks, buildings and other mobs: nothing blocks it, and it never blocks you
        stamina: 3,
        moveCost: 1,
        attackCost: 1,
        healCost: 0, heal: 0,
        range: 1,
        safeDistance: 6,
        lifesteal: 1,      // heals itself by (its damage x 1) for every hit it lands
        drops: [ { item: "Bat Wing", chance: 0.6, min: 1, max: 1 }, { item: "Mana Stone", chance: 0.06, min: 1, max: 1 } ],
        scaling: { hp: 0.25, damage: 0.05, stamina: 0.08 },
      },
      boar: {
        name: "Boar",
        hp: 8, damage: 2,
        stamina: 6,
        moveCost: 1,
        attackCost: 2,
        healCost: 0, heal: 0,
        range: 1,
        safeDistance: 6,
        chopsTrees: true,  // knocks trees down on its way to you, so hiding in a forest doesn't work (it can't break rocks or buildings)
        drops: [ { item: "Leather", chance: 0.5, min: 1, max: 1 }, { item: "Mana Stone", chance: 0.06, min: 1, max: 1 } ],
        scaling: { hp: 0.6, damage: 0.06, stamina: 0.1 },
      },
      slimeKing: {
        name: "Slime King", boss: true,
        hp: 200, damage: 4,
        size: 2,
        stamina: 6,
        moveCost: 2,
        attackCost: 3,
        healCost: 0, heal: 0,
        range: 1,
        defense: 3,
        maxDefense: 3,
        safeDistance: 6,
        immuneStun: true,
        grows: { hp: 5, damageEvery: 4, damage: 1 }, // THE RACE: +5 max HP every turn and +1 damage every 4 turns, for as long as he lives
        drops: [ { item: "Slime Core", chance: 1, min: 1, max: 1 }, { item: "Slime Gel", chance: 1, min: 20, max: 40 }, { item: "Mana Stone", chance: 1, min: 3, max: 6 } ],
        scaling: { hp: 4, damage: 0.1, stamina: 0.05 },
      },
      dracula: {
        name: "Dracula", boss: true,
        hp: 250, damage: 4,
        stamina: 6,
        moveCost: 1,
        attackCost: 2,
        healCost: 0, heal: 0,
        range: 1,
        safeDistance: 6,
        immuneStun: true,
        lifesteal: 1,                                  // heals as much as every hit he lands
        summons: { type: "bat", perTurn: 2, max: 6 },  // keeps calling bats...
        feedsOnBats: 3,                                // ...and every one of HIS bats that bites heals him by this much each turn
        drops: [ { item: "Vampire Fang", chance: 1, min: 2, max: 2 }, { item: "Bat Wing", chance: 1, min: 3, max: 6 }, { item: "Mana Stone", chance: 1, min: 4, max: 8 } ],
        scaling: { hp: 6, damage: 0.1, stamina: 0.05 },
      },
      giant: {
        name: "Giant", boss: true,
        hp: 100, damage: 5,
        size: 2,           // a 2x2 block: walks as one and tramples trees, rocks and buildings in its way
        stamina: 6,
        moveCost: 2,       // slow: 3 tiles per turn
        attackCost: 3,     // two heavy hits per turn
        healCost: 0,       // giants don't heal
        heal: 0,
        defense: 1,
        maxDefense: 1,
        range: 1,
        safeDistance: 6,
        immuneStun: true,  // Frostbite and Blizzard can't freeze it
        drops: [ { item: "Giant Core", chance: 1, min: 1, max: 1 }, { item: "Mana Stone", chance: 1, min: 3, max: 6 } ],
        scaling: { hp: 4, damage: 0.12, stamina: 0.1 },
      },
      Tymcio:{
        name: "Tymcio", boss: true,
        hp:1000, damage: 20,
        stamina:12,
        moveCost:1,
        attackCost :10,
        healCost: 0,
        defense: 25,
        maxDefense: 25,
        heal: 0,
        range: 1,
        safeDistance: 6,
        drops: [ { item: "Tymcio's Heart", chance: 1, min: 1, max: 1 }, { item: "Mana Stone", chance: 1, min: 8, max: 25 } ],
      }
    };
    const regenStaminaCost = 1; // a hurt player heals 1 HP at end of turn, paid with next turn's stamina
    let mobSpawnChance = 0.8;    // chance per night turn that a mob spawns
    const maxMobs = 180;
    const spawnMinDist = 5, spawnMaxDist = 11; // spawn ring around the player (in tiles)
    const aggroRange = 70;       // mobs farther than this (walking distance) don't chase
    const despawnAfterTurns = 24; // a mob that stays out of aggro range this many turns (hours) despawns
    const switchCost = 1;        // stamina to equip, swap or unequip an item
    const spiderStartNight = 3; 
    const skeletonStartNight = 7;
    const wolfStartNight = 5;
    const skeletonShare = 0.3;    // share of spawns that are skeletons once they're unlocked
    const spiderShare = 0.2;     // share of spawns that are spiders once they're unlocked
    const slimeShare = 0.25;      // spawn weights: every unlocked type gets one, slimes are always unlocked
    const batStartNight = 2;
    const batShare = 0.2;
    const boarStartNight = 4;
    const boarShare = 0.15;
    const wolfShare = 0.3;       // share of spawns that are wolves once they're unlocked (the rest are slimes)
    const attackCost = 1;        // stamina to hit a mob
    let message = '';
    let messageUntil = 0;
    function showMessage(text) { message = text; messageUntil = Date.now() + 4000; }

    function isDaytime() { return hour >= 6 && hour < 18; }
    // Night 1 starts at 18:00 on day 1 and lasts until 06:00 the next morning
    function nightNumber() { return hour >= 18 ? day : day - 1; }
    function timeLabel() {
      return `Day ${day}, ${String(hour).padStart(2, '0')}:00 (${isDaytime() ? 'Day' : 'Night'})`;
    }
    let Player = document.getElementById('Player');
    let tiles = [];
    // --- Forest generation settings ---
    let forestSeedChance = 0.02;   // chance (0-1) a tile is the "original" tree of a cluster
    let clusterRadius = 4;         // how far a cluster can spread from an original tree
    let clusterMaxChance = 0.6;    // extra tree chance right next to an original tree
    let worldSeed = Math.floor(Math.random() * 1e9);
    let rockChance = 0.04;         // chance (0-1) a non-forest tile is a rock

    // Deterministic random number (0-1) for a tile, so a tile's result never
    // depends on the order the map gets generated in.
    function tileRandom(gx, gy, salt) {
      let h = (Math.imul(gx, 374761393) + Math.imul(gy, 668265263) + Math.imul(salt, 1442695041) + worldSeed) | 0;
      h = Math.imul(h ^ (h >>> 13), 1274126177);
      h ^= h >>> 16;
      h = Math.imul(h, 2246822519);
      h ^= h >>> 13;
      return (h >>> 0) / 4294967296;
    }

    function isForest(gx, gy) {
      // 1. Rare original trees
      if (tileRandom(gx, gy, 1) < forestSeedChance) return true;

      // 2. Chance to grow near original trees, weaker the farther away they are
      let noTreeChance = 1;
      for (let dx = -clusterRadius; dx <= clusterRadius; dx++) {
        for (let dy = -clusterRadius; dy <= clusterRadius; dy++) {
          if (dx === 0 && dy === 0) continue;
          const dist = Math.sqrt(dx * dx + dy * dy);
          if (dist > clusterRadius) continue;
          if (tileRandom(gx + dx, gy + dy, 1) < forestSeedChance) {
            const chance = clusterMaxChance * (1 - dist / (clusterRadius + 1));
            noTreeChance *= (1 - chance);
          }
        }
      }
      return tileRandom(gx, gy, 2) < 1 - noTreeChance;
    }
    let worldTiles = new Map();
    let reachable = new Map(); // tiles the player can actually walk to (key -> steps)
    let cameraX = 0;
    let cameraY = 0;
    let cameraOffsetX = 0;
    let cameraOffsetY = 0;
    Player.style.position = 'absolute';
    Player.style.left = PlayerX + 'px';
    Player.style.top = PlayerY + 'px';

    function getTileKey(gridX, gridY) {
      return `${gridX},${gridY}`;
    }

    function setCanvas() {
      canvas = document.getElementById('mycanvas');
      ctx = canvas.getContext('2d');
      canvas.width = window.innerWidth;
      canvas.height = window.innerHeight;
    }
    window.addEventListener('resize', () => {
      setCanvas();
    });

    function getOrCreateTile(gridX, gridY) {
      const key = getTileKey(gridX, gridY);
      const x = gridX * tileSize;
      const y = gridY * tileSize;

      if (!worldTiles.has(key)) {
        let type = "plain";
        if (isForest(gridX, gridY)) type = "forest";
        else if (tileRandom(gridX, gridY, 3) < rockChance) type = "rock";
        const canMoveTo = type === "plain";

        worldTiles.set(key, {
          x,
          y,
          type,
          baseType: type, // what the world generator made, so a save only needs the tiles that changed since
          CanMoveTo: canMoveTo,
          Enemy: false,
        });
      }

      return worldTiles.get(key);
    }

    // Never put the player inside a tree or rock: the tile under the player is always plain
    function ensureSpawnTile() {
      const t = getOrCreateTile(PlayerX / tileSize, PlayerY / tileSize);
      t.type = "plain";
      t.CanMoveTo = true;
    }

    // Flood-fill outward from the player. Only walkable tiles are expanded,
    // so blocked tiles (forest, enemies) can't be jumped over.
    function computeReachable() {
      reachable = new Map();
      const startGX = Math.round(PlayerX / tileSize);
      const startGY = Math.round(PlayerY / tileSize);

      reachable.set(getTileKey(startGX, startGY), 0);
      const flyers = new Set(mobs.filter(m => m.flying).map(m => getTileKey(m.gx, m.gy))); // bats don't block tiles, but you can't stand on one
      const queue = [{ gx: startGX, gy: startGY, dist: 0 }];
      const dirs = [[1, 0], [-1, 0], [0, 1], [0, -1]];

      while (queue.length > 0) {
        const cur = queue.shift();
        if (cur.dist >= stamina) continue;

        for (const [dx, dy] of dirs) {
          const nx = cur.gx + dx;
          const ny = cur.gy + dy;
          const key = getTileKey(nx, ny);
          if (reachable.has(key)) continue;

          const tile = getOrCreateTile(nx, ny);
          if (!tile.CanMoveTo || tile.Enemy || flyers.has(key)) continue; // blocked: can't enter or pass through

          reachable.set(key, cur.dist + 1);
          queue.push({ gx: nx, gy: ny, dist: cur.dist + 1 });
        }
      }
    }

    function generateVisibleMap() {
      const margin = 5;

      const cameraX = PlayerX + cameraOffsetX;
      const cameraY = PlayerY + cameraOffsetY;

      const minX = Math.floor((cameraX - canvas.width / 2) / tileSize) - margin;
      const maxX = Math.floor((cameraX + canvas.width / 2) / tileSize) + margin;
      const minY = Math.floor((cameraY - canvas.height / 2) / tileSize) - margin;
      const maxY = Math.floor((cameraY + canvas.height / 2) / tileSize) + margin;

      tiles = [];

      for (let x = minX; x <= maxX; x++) {
        for (let y = minY; y <= maxY; y++) {
          tiles.push(getOrCreateTile(x, y));
        }
      }

      computeReachable();
    }

    // --- End turn + inventory ---
    let openMenu = null; // 'inventory', 'crafting' or null
    const inventorySlots = 48;
    const inventoryGrid = document.getElementById('InventoryGrid');
    const slotElements = [];
    for (let i = 0; i < inventorySlots; i++) {
      const slot = document.createElement('div');
      slot.className = 'InventorySlot';
      inventoryGrid.appendChild(slot);
      slotElements.push(slot);
    }

    let selectedItem = null;

    function renderInventory() {
      // equipment can change these, so recalculate whenever the inventory refreshes
      maxStamina = baseMaxStamina + sumEquipped('staminaBonus');
      maxHP = baseMaxHP + sumEquipped('maxHpBonus');
      stamina = Math.min(stamina, maxStamina);
      hp = Math.min(hp, maxHP);
      mana = Math.min(mana, maxMana());
      document.getElementById('SpellsBtn').style.display = spellsUnlocked() ? '' : 'none'; // needs the book or a spell enchant
      if (casting && !spellKnown(casting)) casting = null;
      const names = Object.keys(inventory).filter(n => inventory[n] > 0);
      if (selectedItem && !names.includes(selectedItem)) selectedItem = null;

      slotElements.forEach((slot, i) => {
        const n = names[i];
        slot.innerHTML = n ? `<b>${n}</b><span>x${inventory[n]}</span>` : '';
        slot.classList.toggle('selected', !!n && n === selectedItem);
        slot.onclick = n ? () => { selectedItem = n; renderInventory(); } : null;
      });
      renderEquipped();
      renderEffects();
      renderItemDetails();
    }

    function renderEquipped() {
      const bar = document.getElementById('EquippedBar');
      bar.innerHTML = '';
      for (const slot of Object.keys(equipped)) {
        const box = document.createElement('div');
        box.className = 'EquipSlot';
        const label = slot.charAt(0).toUpperCase() + slot.slice(1);
        box.innerHTML = `<b>${label}:</b> ${equipped[slot] || 'empty'}`;
        if (equipped[slot]) {
          const btn = document.createElement('button');
          btn.textContent = `Unequip (${switchCost} stamina)`;
          btn.disabled = stamina < switchCost;
          btn.onclick = () => unequipItem(slot);
          box.appendChild(btn);
        }
        bar.appendChild(box);
      }
      // sets you are wearing at least one piece of: how far along and whether the bonus is on
      Object.keys(setBonuses).forEach(name => {
        const n = setCount(name);
        if (n === 0) return;
        const b = setBonuses[name];
        const box = document.createElement('div');
        box.className = 'EquipSlot';
        if (setActive(name)) {
          box.style.color = '#8dff8d';
          box.innerHTML = `<b>Set &mdash; ${b.name} (ACTIVE):</b> ${b.text}`;
        } else {
          box.innerHTML = `<b>Set &mdash; ${b.name}:</b> ${n} / ${b.pieces} pieces`;
        }
        bar.appendChild(box);
      });
    }

    function renderItemDetails() {
      const box = document.getElementById('ItemDetails');
      box.innerHTML = '';
      if (!selectedItem) {
        box.textContent = 'Click an item to see what it does.';
        return;
      }
      const d = itemData[selectedItem] || {};
      const info = document.createElement('div');
      let html = `<b>${selectedItem}</b> x${inventory[selectedItem]}<br>${d.description || 'A crafting material.'}`;
      if (d.set && setBonuses[d.set]) {
        const b = setBonuses[d.set];
        html += `<br><i>Set bonus &mdash; ${b.name} (${setCount(d.set)} / ${b.pieces} pieces worn): ${b.text}</i>`;
      }
      info.innerHTML = html;
      box.appendChild(info);

      if (d.type === 'consumable') {
        const btn = document.createElement('button');
        btn.textContent = 'Use';
        btn.disabled = isUseless(d); // don't waste it
        btn.onclick = () => useItem(selectedItem);
        box.appendChild(btn);
      }
      if (isWearable(d)) {
        const btn = document.createElement('button');
        btn.textContent = `Equip (${switchCost} stamina)`;
        btn.disabled = stamina < switchCost;
        btn.onclick = () => equipItem(selectedItem);
        box.appendChild(btn);
      }
      if (d.type === 'placeable') {
        const btn = document.createElement('button');
        btn.textContent = 'Place';
        btn.onclick = () => startPlacing(selectedItem);
        box.appendChild(btn);
      }
    }

    function isWearable(d) { return d.type === 'equipment' || d.type === 'armor'; }

    function totalDefense() {
      return sumEquipped('defense') + effectLevel('ward'); // gear + set bonuses + Ward
    }

    function isUseless(d) {
      return (!!d.staminaRestore && stamina >= maxStamina) || (!!d.hpRestore && hp >= maxHP)
        || (!!d.summon && mobs.some(m => m.type === d.summon)); // only one summoned mob at a time
    }

    // Where a summoned mob (possibly 2x2) can appear: a clear block of plain ground at least 3 tiles from you,
    // as close as possible. Returns [gx, gy] or null if there is no room.
   
    function useItem(name) {
      const d = itemData[name];
      if (!d || d.type !== 'consumable' || !inventory[name]) return;
      if (isUseless(d)) return;
      if (d.summon) { // Giant Horn: call the mob next to you
        const spot = findSpawnSpot(d.summon);
        if (!spot) { showMessage('There is no room to summon here'); return; } // not used up
        pushUndo(null);
        inventory[name]--;
        addMob(d.summon, spot[0], spot[1]);
        showMessage(d.summonMessage || 'The ground shakes... a Giant answers the horn!');
        renderInventory();
        generateVisibleMap();
        return;
      }
      pushUndo(null);
      inventory[name]--;
      if (d.staminaRestore) stamina = Math.min(maxStamina, stamina + d.staminaRestore);
      if (d.hpRestore) hp = Math.min(maxHP, hp + d.hpRestore);
      renderInventory();
      generateVisibleMap(); // stamina changed, so reachable tiles change
    }

    function equipItem(name) {
      const d = itemData[name];
      if (!d || !isWearable(d) || !inventory[name] || stamina < switchCost) return;
      pushUndo(null);
      stamina -= switchCost;
      const old = equipped[d.slot];
      inventory[name]--;
      if (old) inventory[old] = (inventory[old] || 0) + 1; // swap the old item back
      equipped[d.slot] = name;
      renderInventory();
      generateVisibleMap(); // stamina changed, so reachable tiles change
    }

    function unequipItem(slot) {
      const name = equipped[slot];
      if (!name || stamina < switchCost) return;
      pushUndo(null);
      stamina -= switchCost;
      equipped[slot] = null;
      inventory[name] = (inventory[name] || 0) + 1;
      renderInventory();
      generateVisibleMap();
    }
    renderInventory();

    // --- Building ---
    // Buildings are solid tiles with HP. Enemies break them when they have to.
    function isBuilding(t) { return ['crate', 'furnace', 'enchanter', 'pressurizer', 'arcanetable'].includes(t.type); }

    let placing = null; // name of the placeable item being placed, or null

    // Leave placing mode (and spell aiming) without doing anything. Same as pressing Esc.
    function cancelAction() {
      if (!placing && !casting) return;
      placing = null;
      casting = null;
      showMessage('Cancelled');
    }

    function startPlacing(name) {
      placing = name;
      setMenu(null);
      showMessage('Click a blue tile next to you to place it (Esc or the Cancel button to stop)');
    }

    function canPlace(tile) {
      const d = placing && itemData[placing];
      return !!d && inventory[placing] > 0 && tile.type === 'plain' && !tile.Enemy
        && isAdjacentToPlayer(tile) && stamina >= d.placeCost;
    }

    function placeBuilding(tile) {
      const d = itemData[placing];
      pushUndo({ tile, type: tile.type, CanMoveTo: tile.CanMoveTo });
      inventory[placing]--;
      stamina -= d.placeCost;
      tile.type = d.build || 'crate';
      tile.CanMoveTo = false; // blocks the player and (until broken) enemies
      tile.hp = d.hp;
      tile.maxHp = d.hp;
      tile.pathValue = d.pathValue || 0; // extra "value" enemies add when deciding whether to break it
      if (isMachine(tile)) { tile.queue = {}; tile.ready = {}; } // machines: items being made / ready to collect
      if (!inventory[placing]) placing = null;
      renderInventory();
      generateVisibleMap();
    }

    // --- Machines (Furnace, Pressurizer) ---
    // A machine has a list of recipes. Starting one uses its ingredients straight away; it is finished when the
    // turn ends, and then you collect the result. tile.queue = being made, tile.ready = waiting to be collected
    // (both: item name -> count).
    const machines = {
      furnace: {
        title: "Furnace", verb: "Smelt",
        text: "Smelting costs the item you want to smelt + 1 Plank as fuel and takes 1 turn.",
        recipes: [
          { out: "Iron Ingot", amount: 1, needs: { "Iron Ore": 1, Plank: 1 } },
          { out: "Burnt Bone", amount: 1, needs: { Bone: 1, Plank: 1 } },
        ],
      },
      pressurizer: {
        title: "Pressurizer", verb: "Press",
        text: "Squeezes a lot of Burnt Bones into a Diamond and takes 1 turn.",
        recipes: [
          { out: "Diamond", amount: 1, needs: { "Burnt Bone": 6 } },
        ],
      },
    };
    let activeMachine = null;

    function isMachine(t) { return !!machines[t.type]; }
    function mapTotal(m) { return Object.values(m || {}).reduce((a, b) => a + b, 0); }

    function openMachine(tile) {
      activeMachine = tile;
      setMenu('furnace'); // the shared machine panel
    }

    function canRunRecipe(r) {
      return Object.entries(r.needs).every(([item, amt]) => (inventory[item] || 0) >= amt);
    }

    function machineUndo(f) {
      pushUndo({ tile: f, type: f.type, CanMoveTo: f.CanMoveTo, props: { queue: { ...f.queue }, ready: { ...f.ready } } });
    }

    function runRecipe(r) {
      const f = activeMachine;
      if (!f || !canRunRecipe(r)) return;
      machineUndo(f);
      for (const [item, amt] of Object.entries(r.needs)) inventory[item] -= amt;
      f.queue[r.out] = (f.queue[r.out] || 0) + r.amount; // finishes when the turn ends
      renderInventory();
      renderMachine();
    }

    function collectReady() {
      const f = activeMachine;
      if (!f || mapTotal(f.ready) === 0) return;
      machineUndo(f);
      for (const [item, n] of Object.entries(f.ready)) inventory[item] = (inventory[item] || 0) + n;
      f.ready = {};
      renderInventory();
      renderMachine();
    }

    // Everything being made finishes when the turn ends (1 turn)
    function finishSmelting() {
      worldTiles.forEach(t => {
        if (isMachine(t) && mapTotal(t.queue) > 0) {
          for (const [item, n] of Object.entries(t.queue)) t.ready[item] = (t.ready[item] || 0) + n;
          t.queue = {};
        }
      });
    }

    function renderMachine() {
      const box = document.getElementById('FurnaceContent');
      box.innerHTML = '';
      const f = activeMachine;
      if (!f) return;
      const def = machines[f.type];
      document.getElementById('MachineTitle').textContent = def.title;
      document.getElementById('MachineInfo').textContent = def.text;
      const list = m => Object.keys(m || {}).length ? Object.entries(m).map(([k, v]) => `${v} ${k}`).join(', ') : 'nothing';

      const info = document.createElement('p');
      info.innerHTML = `Being made (done when the turn ends): <b>${list(f.queue)}</b><br>` +
        `Ready to collect: <b>${list(f.ready)}</b>`;
      box.appendChild(info);

      def.recipes.forEach(r => {
        const btn = document.createElement('button');
        btn.textContent = `${def.verb} ${r.out} (${Object.entries(r.needs).map(([k, v]) => `${v} ${k}`).join(' + ')})`;
        btn.style.marginBottom = '8px';
        btn.disabled = !canRunRecipe(r);
        btn.onclick = () => runRecipe(r);
        box.appendChild(btn);
      });

      const collectBtn = document.createElement('button');
      collectBtn.textContent = 'Collect';
      collectBtn.disabled = mapTotal(f.ready) === 0;
      collectBtn.onclick = collectReady;
      box.appendChild(collectBtn);
    }

    // --- Mining ---
    function isAdjacentToPlayer(tile) {
      const dx = Math.abs(tile.x - PlayerX) / tileSize;
      const dy = Math.abs(tile.y - PlayerY) / tileSize;
      return dx + dy === 1; // directly up, down, left or right
    }

    function mineCost(res) {
      const tool = equipped.tool && itemData[equipped.tool];
      const discount = tool && tool.mineDiscount ? tool.mineDiscount : 0;
      return Math.max(1, res.cost - discount);
    }

    function mineYield(res) {
      const tool = equipped.tool && itemData[equipped.tool];
      return res.amount + (tool && tool.yieldBonus ? tool.yieldBonus : 0);
    }

    function canMine(tile) {
      const res = terrainResources[tile.type];
      return !!res && isAdjacentToPlayer(tile) && stamina >= mineCost(res);
    }

    function mineTile(tile) {
      const res = terrainResources[tile.type];
      const wasRock = tile.type === 'rock';
      // Roll once per tile and remember it, so undoing and mining again can't re-roll the luck
      if (!tile.rolls) tile.rolls = { bonus: (res.bonuses || []).map(() => Math.random()), tymcio: Math.random() };
      pushUndo({ tile, type: tile.type, CanMoveTo: tile.CanMoveTo });
      const paid = mineCost(res);
      stamina -= paid;
      const toolNow = equipped.tool && itemData[equipped.tool];
      // Momentum enchant: the first chop/mine each turn refunds some stamina (never more than it cost)
      if (!minedThisTurn && toolNow && toolNow.momentum) stamina += Math.min(toolNow.momentum, paid);
      minedThisTurn = true;
      inventory[res.item] = (inventory[res.item] || 0) + mineYield(res);
      const tool = equipped.tool && itemData[equipped.tool];
      const luck = (tool && tool.luck) || 0;
      const found = [];
      (res.bonuses || []).forEach((b, i) => {
        if (tile.rolls.bonus[i] < b.chance * (1 + 0.5 * luck)) { // Lucky enchant: +50% bonus chance per level
          inventory[b.item] = (inventory[b.item] || 0) + 1;
          found.push(b.item);
        }
      });
      if (found.length) showMessage('Found ' + found.join(', ') + '!');
      tile.type = res.becomes;
      tile.CanMoveTo = res.becomes !== "forest";
      if (res.becomes === 'plain') { delete tile.hp; delete tile.maxHp; } // a half-chopped tree is gone now
      if (wasRock && tile.rolls.tymcio < 0.001) {
        showMessage('Tymcio has spawned');
        spawnTymcio();
      }
      renderInventory();
      generateVisibleMap(); // the cleared tile may open up new paths
    }

    // --- Effects ---
    // effectTypes: onTick(level) runs at the start of each of your turns while the effect lasts and returns a
    // short message (or null). describe(level) is the text shown in the Inventory under "Effects".
    // beneficial effects (like Ward) are not shortened by Resolve and are not removed by Cleanse.
    const effectTypes = {
      drain: {
        name: "Drain",
        color: '#c58cff',
        describe: l => `Costs you ${l} stamina at the start of each of your turns.`,
        onTick(level) { // costs 1 stamina per level
          const lost = Math.min(stamina, level);
          stamina -= lost;
          return lost > 0 ? `Drain: -${lost} stamina` : null;
        },
      },
      bleed: {
        name: "Bleed",
        color: '#ff6b6b',
        describe: l => `Costs you ${l} HP at the start of each of your turns.`,
        onTick(level) { // costs 1 HP per level
          hp -= level;
          lastHitBy = ['Bleed'];
          return `Bleed: -${level} HP`;
        },
      },
      ward: {
        name: "Ward",
        color: '#7ad1ff',
        beneficial: true,
        describe: l => `Blocks ${l} extra damage from enemy attacks each turn, on top of your armor.`,
      },
      frenzy: {
        name: "Frenzy",
        color: '#ff9a3c',
        beneficial: true,
        describe: l => `Your melee hits deal +${l} damage.`,
      },
    };

    // Re-applying an effect refreshes its duration and keeps the higher level (they don't stack)
    function addEffect(type, level, turns) {
      if (!effectTypes[type].beneficial) turns = Math.max(1, turns - sumEquipped('resolve')); // Resolve enchant: effects wear off sooner
      const e = effects.find(x => x.type === type);
      if (e) { e.level = Math.max(e.level, level); e.turns = Math.max(e.turns, turns); }
      else effects.push({ type, level, turns });
    }

    function effectLevel(type) {
      const e = effects.find(x => x.type === type);
      return e ? e.level : 0;
    }

    function hasHarmfulEffect() { return effects.some(e => !effectTypes[e.type].beneficial); }

    function tickEffects() {
      const notes = [];
      effects.forEach(e => {
        const def = effectTypes[e.type];
        const note = def.onTick ? def.onTick(e.level) : null;
        if (note) notes.push(note);
        e.turns--;
      });
      effects = effects.filter(e => e.turns > 0);
      return notes;
    }

    // The "Effects" list in the Inventory: what is on you, how long it lasts and what it does
    function renderEffects() {
      const box = document.getElementById('EffectsBar');
      box.innerHTML = '<b>Effects</b>';
      if (effects.length === 0) {
        const none = document.createElement('div');
        none.className = 'EffectRow';
        none.textContent = 'You are not under any effects.';
        box.appendChild(none);
        return;
      }
      effects.forEach(e => {
        const def = effectTypes[e.type];
        const row = document.createElement('div');
        row.className = 'EffectRow';
        row.innerHTML = `<b style="color:${def.color}">${def.name} (level ${e.level})</b> &mdash; ${e.turns} turn${e.turns === 1 ? '' : 's'} left<br>${def.describe(e.level)}`;
        box.appendChild(row);
      });
    }

    // --- Mana + spells ---
    function sumEquipped(stat) {
      let total = Object.values(equipped).reduce((sum, name) => sum + ((name && itemData[name][stat]) || 0), 0);
      for (const [name, b] of Object.entries(setBonuses)) { // plus the bonus of every armor set you are wearing in full
        if (b.stats && b.stats[stat] && setActive(name)) total += b.stats[stat];
      }
      return total;
    }
    function maxMana() { return sumEquipped('mana'); }          // capacity comes from Mage armor and enchants
    function spellPower() { return sumEquipped('spellPower'); } // extra damage for damage spells
    function spellThrift() { return sumEquipped('spellThrift'); } // spells cost this much less mana (minimum 1)

    // Item sets (Ranger...): every piece carries `set: "<name>"`; wearing setBonuses[name].pieces of them turns the bonus on
    function setCount(set) { return Object.values(equipped).filter(n => n && itemData[n].set === set).length; }
    function setActive(set) { return setCount(set) >= setBonuses[set].pieces; }

    // Two ways to have spells:
    //  - Wizard: the Spell Book is your equipped weapon. You can cast every spell you have UNLOCKED, at full strength.
    //    You start with Mana Bolt, Mend and Cleanse. The rest are bought with Mana Stones at an Arcane Table,
    //    which also upgrades them (up to maxSpellLevel).
    //  - Spell enchants on gear teach you one spell (even a locked one), no Book needed, but only a weaker
    //    version: +1 mana cost and -1 damage/healing. Each spell enchant also adds a little mana capacity.
    function hasBook() { return !!(equipped.weapon && itemData[equipped.weapon].spellbook); }
    // Blood weapons (Blood Bow / Blood Blade) give Blood arts that cost HP; Bat Wings give Wing Dive (2 HP for 1 stamina)
    function weaponBlood() { return (equipped.weapon && itemData[equipped.weapon].blood) || null; }
    function hasWings() { return !!(equipped.back && itemData[equipped.back].wings); }
    function grantedSpells() {
      const set = new Set();
      Object.values(equipped).forEach(n => { if (n) (itemData[n].spellGrants || []).forEach(k => set.add(k)); });
      return set;
    }
    function isHpAbility(key) { return !!(spells[key].bloodArt || spells[key].wings); } // costs HP instead of mana
    function isUnlocked(key) { return isHpAbility(key) || (spellLevels[key] || 0) >= 1; }
    function spellLevel(key) { return spellLevels[key] || 1; }
    function spellsUnlocked() { return hasBook() || grantedSpells().size > 0 || !!weaponBlood() || hasWings(); }
    function spellKnown(key) {
      const sp = spells[key];
      if (sp.bloodArt) return weaponBlood() === sp.bloodArt;
      if (sp.wings) return hasWings();
      return (hasBook() && isUnlocked(key)) || grantedSpells().has(key);
    }
    function spellWeak(key) { return !isHpAbility(key) && !(hasBook() && isUnlocked(key)); } // gear-taught or not unlocked: weaker

    // Every spell:  cost = mana, target = "enemy" (click an enemy), "tile" (click a tile) or "self" (cast at once).
    // Numbers listed in `grow` go up by that much for every spell level above 1.
    // unlock = Mana Stones to unlock it at an Arcane Table (0 = you start with it).
    // upgradeBase = Mana Stones for level 1 -> 2; every next level costs spellUpgradeGrowth times more.
    const spells = {
      manaBolt: { name: "Mana Bolt", cost: 2, target: "enemy", range: 5, damage: 3, grow: { damage: 1 }, unlock: 0, upgradeBase: 3, levelText: "+1 damage",
        text: n => `Hits one enemy up to ${n.range} tiles away for ${n.dmg} damage.` },
      mend:     { name: "Mend", cost: 3, target: "self", heal: 5, grow: { heal: 2 }, unlock: 0, upgradeBase: 3, levelText: "+1 healing",
        text: n => `Restores ${n.heal} HP.` },
      cleanse:  { name: "Cleanse", cost: 2, target: "self", heal: 0, grow: { heal: 2 }, unlock: 0, upgradeBase: 3, levelText: "heals 2 HP more",
        text: n => `Removes harmful effects (Drain, Bleed...) from you.` + (n.heal ? ` Also heals ${n.heal} HP.` : '') },
      fireball: { name: "Fireball", cost: 5, target: "tile", range: 4, damage: 3, area: "plus", grow: { damage: 1 }, unlock: 6, upgradeBase: 4, levelText: "+1 damage",
        text: n => `Explodes on a tile up to ${n.range} tiles away and hits that tile and the 4 tiles next to it (a + shape) for ${n.dmg} damage each. ` },
      drain:   { name: "Drain", cost: 4, target: "enemy", range: 4, damage: 3, heal: 2, grow: { damage: 1, heal: 1 }, unlock: 5, upgradeBase: 4, levelText: "+1 damage and +1 healing",
        text: n => `Hits one enemy up to ${n.range} tiles away for ${n.dmg} damage and heals you for ${n.heal} HP.` },
      frostbite: { name: "Frostbite", cost: 4, target: "enemy", range: 4, damage: 2, stun: 1, grow: { damage: 1, stun: 0.5 }, unlock: 6, upgradeBase: 4, levelText: "+1 damage, and frozen for 2 turns at level 3",
        text: n => `Hits one enemy up to ${n.range} tiles away for ${n.dmg} damage and freezes it for ${n.stun} turn${n.stun === 1 ? '' : 's'}: it can't move or attack.` },
      barrier:  { name: "Barrier", cost: 4, target: "self", ward: 2, wardTurns: 3, grow: { ward: 1 }, unlock: 8, upgradeBase: 5, levelText: "+1 ward",
        text: n => `Wards you for 3 turns: blocks ${n.ward} extra damage from enemy attacks each turn, on top of your armor.` },
      blink:    { name: "Blink", cost: 3, target: "tile", action: "blink", range: 3, grow: { range: 1 }, unlock: 8, upgradeBase: 5, levelText: "+1 range",
        text: n => `Teleports you to an empty tile up to ${n.range} tiles away (clear line needed). ` },
      chain:    { name: "Chain Lightning", cost: 6, target: "enemy", range: 5, damage: 3, jumps: 2, grow: { damage: 1, jumps: 1 }, unlock: 12, upgradeBase: 6, levelText: "+1 damage and +1 jump",
        text: n => `Strikes an enemy up to ${n.range} tiles away for ${n.dmg} damage, then jumps to up to ${n.jumps} more enemies (each within 2 tiles of the last one) for the same damage.` },
      meteor:   { name: "Meteor", cost: 9, target: "tile", range: 5, damage: 5, area: "square", grow: { damage: 1 }, unlock: 20, upgradeBase: 8, levelText: "+1 damage",
        text: n => `Crashes down on a tile up to ${n.range} tiles away: everything in the 3x3 area around it takes ${n.dmg} damage. ` },
      blizzard:  { name: "Blizzard", cost: 12, target: "tile", range: 4, damage: 3, area: "square", stun: 1, grow: { damage: 1, stun: 0.5 }, unlock: 20, upgradeBase: 11, levelText: "+1 damage and +0.5 stun",
        text: n => `Hits a 3x3 area up to ${n.range} tiles away for ${n.dmg} damage and freezes enemies for ${n.stun} turn${n.stun === 1 ? '' : 's'}. ` },
      // --- Blood arts (need a Blood Bow / Blood Blade) and Wing Dive (needs Bat Wings): they cost HP, never mana,
      //     and can never kill you (you need more HP than the cost) ---
      crimsonVolley: { name: "Crimson Volley", bloodArt: "bow", hpCost: 4, cost: 0, target: "enemy",
        text: n => `Needs an arrow. Shoots an enemy in bow range for DOUBLE damage, makes it bleed one level harder than your bow does, and you heal from the hit.` },
      bloodRupture:  { name: "Blood Rupture", bloodArt: "bow", hpCost: 3, cost: 0, target: "self",
        text: n => `Every bleeding enemy takes 3 damage for each bleed level and turn it has left, and its bleeding stops.` },
      crimsonSlash:  { name: "Crimson Slash", bloodArt: "blade", hpCost: 3, cost: 0, target: "enemy", range: 1,
        text: n => `Slash an adjacent enemy for DOUBLE damage. You heal half of the damage back, plus your lifesteal.` },
      bloodFrenzy:   { name: "Blood Frenzy", bloodArt: "blade", hpCost: 5, cost: 0, target: "self",
        text: n => `For 3 turns your melee hits deal +2 damage.` },
      wingDive:      { name: "Wing Dive", wings: true, hpCost: 2, cost: 0, target: "self",
        text: n => `Pay 2 HP for +1 stamina. Once per turn.` },
    };

    function spellStat(key, stat) {
      const sp = spells[key];
      return (sp[stat] || 0) + ((sp.grow && sp.grow[stat]) || 0) * (spellLevel(key) - 1);
    }
    function spellCost(key) { return isHpAbility(key) ? 0 : Math.max(1, spells[key].cost - spellThrift()) + (spellWeak(key) ? 1 : 0); }
    function spellHpCost(key) { return spells[key].hpCost || 0; }
    // How far an aimed spell reaches (Crimson Volley uses your bow's range)
    function spellRange(key) {
      if (key === 'crimsonVolley') { const w = currentWeapon(); return (w && w.range ? w.range : 0) + sumEquipped('bowRange'); }
      return spellStat(key, 'range');
    }
    function spellDamage(key) {
      const base = spellStat(key, 'damage');
      return base > 0 ? Math.max(1, base - (spellWeak(key) ? 1 : 0)) + spellPower() : 0;
    }
    function spellHeal(key) {
      const base = spellStat(key, 'heal');
      return base > 0 ? Math.max(1, base - (spellWeak(key) ? 1 : 0)) : 0;
    }
    // All the numbers a spell's description needs, for its current level
    function spellNumbers(key) {
      return {
        dmg: spellDamage(key), heal: spellHeal(key), range: spellStat(key, 'range'),
        stun: Math.floor(spellStat(key, 'stun')), jumps: Math.floor(spellStat(key, 'jumps')), ward: Math.floor(spellStat(key, 'ward')),
      };
    }

    function spellUseless(key) {
      if (key === 'mend') return hp >= maxHP;
      if (key === 'cleanse') return !hasHarmfulEffect() && (spellHeal(key) === 0 || hp >= maxHP);
      if (key === 'crimsonVolley') return !rangedReady();            // needs an arrow
      if (key === 'bloodRupture') return !mobs.some(m => m.bleed);   // nobody is bleeding
      if (key === 'wingDive') return wingUsed;                       // once per turn
      return false;
    }
    function canCastSpell(key) {
      if (!spellKnown(key) || mana < spellCost(key) + SpellSickness || spellUseless(key)) return false;
      return hp > spellHpCost(key); // paying with HP can hurt, but never kills you
    }

    function castSpell(key) {
      if (!canCastSpell(key)) return;
      const sp = spells[key];
      if (sp.target !== 'self') { // aimed spell: now pick a target on the map
        casting = key;
        setMenu(null);
        showMessage(`Click a target to cast ${sp.name} (Esc or the Cancel button to stop)`);
        return;
      }
      pushUndo(null);
      mana -= spellCost(key) + SpellSickness;
      hp -= spellHpCost(key);
      let msg = `Cast ${sp.name}`;
      if (key === 'mend') hp = Math.min(maxHP, hp + spellHeal(key));
      if (key === 'cleanse') {
        effects = effects.filter(e => effectTypes[e.type].beneficial); // only the harmful ones go
        hp = Math.min(maxHP, hp + spellHeal(key));
      }
      if (key === 'barrier') addEffect('ward', Math.floor(spellStat(key, 'ward')), sp.wardTurns);
      if (key === 'bloodFrenzy') addEffect('frenzy', 2, 3);
      if (key === 'wingDive') { stamina += 1; wingUsed = true; msg = 'Wing Dive: +1 stamina'; } // can go over your max for this turn
      if (key === 'bloodRupture') {
        let burst = 0;
        mobs.slice().forEach(m => {
          if (!m.bleed) return;
          const dmg = m.bleed.level * m.bleed.turns * 3;
          delete m.bleed;
          m.hp -= dmg;
          burst++;
          if (m.hp <= 0) { removeMob(m); giveDrops(m); }
        });
        msg = `Blood Rupture burst ${burst} bleeding enem${burst === 1 ? 'y' : 'ies'}`;
      }
      if (spellCost(key) > 1 ) SpellSickness++; 
      showMessage(msg);
      renderSpells();
      renderInventory();
      generateVisibleMap();
    }

    function canCastAt(tile) {
      if (!casting || !spellKnown(casting)) return false;
      const sp = spells[casting];
      if (mana < spellCost(casting) + SpellSickness || hp <= spellHpCost(casting)) return false;
      if (sp.target === 'enemy' && !enemyOn(tile)) return false;
      if (sp.target === 'tile') {
        if (sp.action === 'blink') { if (!tile.CanMoveTo || enemyOn(tile)) return false; } // an empty walkable tile
        else if (!(tile.CanMoveTo || enemyOn(tile))) return false;                         // walkable ground only
      }
      const dist = Math.abs(tile.x - PlayerX) / tileSize + Math.abs(tile.y - PlayerY) / tileSize;
      return dist > 0 && dist <= spellRange(casting) && hasLineOfSight(tile, PlayerX, PlayerY);
    }

    // The enemies Chain Lightning hits: the target, then up to `jumps` more, each the nearest one within 2 tiles of the last
    function chainTargets(first, jumps) {
      const hit = [first];
      let last = first;
      for (let j = 0; j < jumps; j++) {
        let best = null, bestD = 99;
        mobs.forEach(m => {
          if (hit.includes(m)) return;
          const d = Math.abs(m.gx - last.gx) + Math.abs(m.gy - last.gy);
          if (d <= 2 && d < bestD) { best = m; bestD = d; }
        });
        if (!best) break;
        hit.push(best);
        last = best;
      }
      return hit;
    }

    function castAt(tile) {
      const key = casting;
      const sp = spells[key];
      const gx = tile.x / tileSize, gy = tile.y / tileSize;
      if (sp.target === 'enemy' && !mobAt(gx, gy)) return;
      pushUndo(null);
      mana -= spellCost(key) + SpellSickness;
      hp -= spellHpCost(key); // Blood arts are paid in HP
      if (spellCost(key) > 1 ) SpellSickness++;
      if (sp.action === 'blink') {
        PlayerX = tile.x;
        PlayerY = tile.y;
        casting = null;
        showMessage('Blinked!');
      } else {
        let dmg = spellDamage(key);
        const stun = Math.floor(spellStat(key, 'stun'));
        if (key === 'crimsonVolley') {                       // double bow damage, uses an arrow
          const ammo = currentAmmo();
          dmg = weaponDamage() * 2;
          if (ammo) inventory[ammo]--;
        }
        if (key === 'crimsonSlash') dmg = weaponDamage() * 2; // double melee damage
        let targets = [];
        if (key === 'chain') {
          targets = chainTargets(mobAt(gx, gy), Math.floor(spellStat(key, 'jumps')));
        } else if (sp.target === 'enemy') {
          targets = [mobAt(gx, gy)];
        } else {
          const cells = sp.area === 'plus' ? [[0, 0], [1, 0], [-1, 0], [0, 1], [0, -1]]
            : sp.area === 'square' ? [-1, 0, 1].flatMap(dx => [-1, 0, 1].map(dy => [dx, dy]))
            : [[0, 0]];
          // a big mob covering several cells is hit once; a bat hovering over another mob is hit too
          cells.forEach(([dx, dy]) => mobsAt(gx + dx, gy + dy).forEach(m => { if (!targets.includes(m)) targets.push(m); }));
        }
        targets.forEach(mob => {
          mob.hp -= dmg;
          if (stun > 0 && !mobTypes[mob.type].immuneStun) mob.stun = Math.max(mob.stun || 0, stun); // frozen mobs skip their next turn(s)
          if (key === 'crimsonVolley') applyBleed(mob, weaponStat('bleed') + 1, weaponStat('bleedTurns') || 3);
          if (mob.hp <= 0) {
            removeMob(mob);
            giveDrops(mob);
          }
        });
        if (key === 'crimsonVolley' || key === 'crimsonSlash') { // blood weapon lifesteal
          let heal = weaponStat('lifesteal');
          if (key === 'crimsonSlash') heal += Math.ceil(dmg / 2);
          hp = Math.min(maxHP, hp + heal);
        }
        if (spellHeal(key) > 0 && key === 'drain') hp = Math.min(maxHP, hp + spellHeal(key));
        if (sp.area || key === 'chain') showMessage(`${sp.name} hit ${targets.length} enem${targets.length === 1 ? 'y' : 'ies'}`);
        if (mana < spellCost(key) + SpellSickness || hp <= spellHpCost(key)) casting = null; // out of mana / HP: stop aiming
      }
      renderInventory();
      generateVisibleMap();
    }

    function renderSpells() {
      const info = document.getElementById('SpellsInfo');
      const box = document.getElementById('SpellsContent');
      box.innerHTML = '';
      if (!spellsUnlocked()) {
        info.textContent = 'Equip a Spell Book (or gear with a spell enchant) for spells, a Blood Bow / Blood Blade for blood arts, or Bat Wings for Wing Dive.';
        return;
      }
      const notes = [];
      if (hasBook() || grantedSpells().size > 0 || maxMana() > 0) {
        notes.push(maxMana() > 0
          ? `Mana: ${mana} / ${maxMana()}  (regenerates ${manaRegen + sumEquipped('manaRegen')} per turn)`
          : 'You have no mana capacity. Wear Mage armor or gear with a spell enchant to hold mana.');
        notes.push('Spells from gear enchants (or ones you haven\'t unlocked) are weaker: +1 mana cost, -1 damage/healing.');
      }
      if (weaponBlood() || hasWings()) notes.push(`HP: ${hp} / ${maxHP}. Blood arts and Wing Dive cost HP, but never kill you.`);
      info.textContent = notes.join('  |  ');
      const groups = [['Spells (cost mana)', k => !isHpAbility(k)], ['Blood arts and wings (cost HP)', k => isHpAbility(k)]];
      groups.forEach(([title, test]) => {
        const keys = Object.keys(spells).filter(k => test(k) && spellKnown(k));
        if (keys.length === 0) return;
        const heading = document.createElement('h3');
        heading.textContent = title;
        box.appendChild(heading);
        keys.forEach(key => {
          const sp = spells[key];
          const row = document.createElement('div');
          row.className = 'CraftRecipe';
          const costText = isHpAbility(key) ? `${spellHpCost(key)} HP` : `${spellCost(key) + SpellSickness} mana`;
          const levelText = isHpAbility(key) ? '' : ` (level ${spellLevel(key)})`;
          row.innerHTML = `<span><b>${sp.name}</b>${levelText} &mdash; ${costText}${spellWeak(key) ? ' &mdash; <i>weak version</i>' : ''}<br>${sp.text(spellNumbers(key))}</span>`;
          const btn = document.createElement('button');
          btn.textContent = 'Use';
          btn.disabled = !canCastSpell(key);
          btn.onclick = () => castSpell(key);
          row.appendChild(btn);
          box.appendChild(row);
        });
      });
    }

    // --- Arcane Table: unlock and upgrade spells with Mana Stones ---
    const maxSpellLevel = 8;
    const spellUpgradeGrowth = 2; // each upgrade costs this many times more than the one before
    let activeArcane = null;

    function openArcane(tile) {
      activeArcane = tile;
      setMenu('arcane');
    }

    // Mana Stones for the next step (unlock, or the next level), or null if the spell is at max level
    function spellStepCost(key) {
      const sp = spells[key];
      if (!isUnlocked(key)) return sp.unlock;
      const lvl = spellLevel(key);
      return lvl >= maxSpellLevel ? null : sp.upgradeBase * Math.pow(spellUpgradeGrowth, lvl - 1);
    }
    function canBuySpellStep(key) {
      const cost = spellStepCost(key);
      return cost !== null && (inventory['Mana Stone'] || 0) >= cost;
    }
    function buySpellStep(key) {
      if (!canBuySpellStep(key)) return;
      const cost = spellStepCost(key);
      const wasUnlocked = isUnlocked(key);
      pushUndo(null);
      inventory['Mana Stone'] -= cost;
      spellLevels[key] = wasUnlocked ? spellLevel(key) + 1 : 1;
      showMessage(wasUnlocked ? `${spells[key].name} is now level ${spellLevels[key]}!` : `Unlocked ${spells[key].name}!`);
      renderInventory();
      renderArcane();
    }

    function renderArcane() {
      document.getElementById('MaxSpellLevelText').textContent = maxSpellLevel;
      document.getElementById('SpellGrowthText').textContent = spellUpgradeGrowth;
      const box = document.getElementById('ArcaneContent');
      box.innerHTML = '';
      const have = document.createElement('p');
      have.innerHTML = `You have <b>${inventory['Mana Stone'] || 0}</b> Mana Stones.`;
      box.appendChild(have);
      Object.keys(spells).forEach(key => {
        if (isHpAbility(key)) return; // blood arts and wings aren't bought here
        const sp = spells[key];
        const unlocked = isUnlocked(key);
        const cost = spellStepCost(key);
        const row = document.createElement('div');
        row.className = 'CraftRecipe';
        row.innerHTML = `<span><b>${sp.name}</b> &mdash; ${unlocked ? `level ${spellLevel(key)} / ${maxSpellLevel}` : 'locked'} &mdash; ${sp.cost} mana<br>` +
          `${sp.text(spellNumbers(key))}<br><i>Each level: ${sp.levelText}</i></span>`;
        const btn = document.createElement('button');
        if (cost === null) btn.textContent = 'Max level';
        else if (!unlocked) btn.textContent = `Unlock (${cost} Mana Stones)`;
        else btn.textContent = `Level ${spellLevel(key) + 1} (${cost} Mana Stones)`;
        btn.disabled = !canBuySpellStep(key);
        btn.onclick = () => buySpellStep(key);
        row.appendChild(btn);
        box.appendChild(row);
      });
    }

    // --- Enchanting ---
    // Enchants are RANDOM: you pay, and the table picks one from the item's list (weighted).
    // The pick is decided before you pay and kept in enchantRolls, so Undo can't be used to re-roll it.
    // Cost: (enchantBaseStones Mana Stones + the materials the item was crafted from, Sticks skipped)
    //       x enchantGrowth ^ (enchants the item already has). So 1x, 3x, 9x, 27x...
    // An item holds up to maxEnchants enchants. It turns into e.g. "Iron Axe [For1 Mom1]".
    // apply(d, level) edits a copy of the item's data. weight = how likely it is to be rolled.
    const enchantBaseStones = 1;
    const enchantGrowth = 3;
    const maxEnchants = 10;

    // Spell enchants: teach one spell (weaker than the Spell Book's) and add +3 mana capacity
    const spellTags = { manaBolt: "Bolt", fireball: "Fire", mend: "Mend", cleanse: "Cln", drain: "Drn", frostbite: "Frz", barrier: "Bar", blink: "Blk", chain: "Chn", meteor: "Met", blizzard: "Bli" };
    function spellEnchants() {
      const out = {};
      Object.keys(spells).filter(k => !isHpAbility(k)).forEach(key => {
        out['spell_' + key] = {
          name: "Spell: " + spells[key].name, tag: "S" + spellTags[key], max: 1, weight: 4 / Object.keys(spells).length, // all spell enchants together stay about as likely as before
          desc: `Lets you cast ${spells[key].name} without a Spell Book (weaker: +1 mana cost, -1 damage/healing). +3 mana capacity`,
          apply: d => { d.spellGrants = [...(d.spellGrants || []), key]; d.mana = (d.mana || 0) + 3; },
        };
      });
      return out;
    }

    const enchantCatalog = {
      tool: {
        fortune:  { name: "Fortune",  tag: "For", max: 3, weight: 3, desc: "+1 resource from chopping and mining per level", apply: (d, l) => { d.yieldBonus = (d.yieldBonus || 0) + l; } },
        lucky:    { name: "Lucky",    tag: "Luc", max: 3, weight: 3, desc: "+50% chance of bonus finds (apples, iron ore, mana stones) per level", apply: (d, l) => { d.luck = (d.luck || 0) + l; } },
        momentum: { name: "Momentum", tag: "Mom", max: 2, weight: 3, desc: "The first chop or mine each turn refunds up to 1 stamina per level (never more than it cost)", apply: (d, l) => { d.momentum = l; } },
        
      },
      sword: {
        sharpness: { name: "Sharpness", tag: "Sha", max: 3, weight: 3, desc: "+1 damage per level", apply: (d, l) => { d.damage = (d.damage || 0) + l; } },
        vampiric:  { name: "Vampiric",  tag: "Vam", max: 3, weight: 3, desc: "Heal 1 HP per level when you kill an enemy", apply: (d, l) => { d.vampiric = l; } },
        plunder:   { name: "Plunder",   tag: "Plu", max: 1, weight: 3, desc: "Enemies drop +1 of every item they drop", apply: (d, l) => { d.plunder = l; } },
        
      },
      bow: {
        power:    { name: "Power",    tag: "Pow", max: 3, weight: 3, desc: "+1 damage per level, at any range", apply: (d, l) => { d.damage = (d.damage || 0) + l; } },
        sniper:   { name: "Sniper",   tag: "Sni", max: 3, weight: 3, desc: "+2 damage per level against targets 3 or more tiles away (nothing up close)", apply: (d, l) => { d.sniper = 2 * l; } },
        longshot: { name: "Longshot", tag: "Lon", max: 2, weight: 3, desc: "+1 range per level", apply: (d, l) => { d.range = (d.range || 0) + l; } },
        
      },
      armor: {
        protection: { name: "Protection", tag: "Pro", max: 2, weight: 3, desc: "+1 defense per level", apply: (d, l) => { d.defense = (d.defense || 0) + l; } },
        vitality:   { name: "Vitality",   tag: "Vit", max: 3, weight: 3, desc: "+2 max HP per level", apply: (d, l) => { d.maxHpBonus = (d.maxHpBonus || 0) + 2 * l; } },
        arcane:     { name: "Arcane",     tag: "Arc", max: 3, weight: 3, desc: "+2 mana capacity per level", apply: (d, l) => { d.mana = (d.mana || 0) + 2 * l; } },
        
      },
      boots: {
        protection: { name: "Protection", tag: "Pro", max: 2, weight: 3, desc: "+1 defense per level", apply: (d, l) => { d.defense = (d.defense || 0) + l; } },
        vitality:   { name: "Vitality",   tag: "Vit", max: 3, weight: 3, desc: "+2 max HP per level", apply: (d, l) => { d.maxHpBonus = (d.maxHpBonus || 0) + 2 * l; } },
        arcane:     { name: "Arcane",     tag: "Arc", max: 3, weight: 3, desc: "+2 mana capacity per level", apply: (d, l) => { d.mana = (d.mana || 0) + 2 * l; } },
        swiftness:  { name: "Swiftness",  tag: "Swi", max: 1, weight: 2, desc: "+1 max stamina per level", apply: (d, l) => { d.staminaBonus = (d.staminaBonus || 0) + l; } },
        flow:      { name: "Flow",      tag: "Flo", max: 2, weight: 2, desc: "+1 mana regeneration per turn per level", apply: (d, l) => { d.manaRegen = (d.manaRegen || 0) + l; } },
        
      },
      book: {
        amplify:   { name: "Amplify",   tag: "Amp", max: 3, weight: 3, desc: "+1 spell power per level", apply: (d, l) => { d.spellPower = (d.spellPower || 0) + l; } },
        thrift:    { name: "Thrift",    tag: "Thr", max: 1, weight: 1, desc: "Spells cost 1 less mana per level (minimum 1)", apply: (d, l) => { d.spellThrift = (d.spellThrift || 0) + l; } },
        reservoir: { name: "Reservoir", tag: "Res", max: 3, weight: 3, desc: "+2 mana capacity per level", apply: (d, l) => { d.mana = (d.mana || 0) + 2 * l; } },
      },
    };

    // The blood weapons get the normal bow / sword enchants plus one of their own
    enchantCatalog.bloodbow = { ...enchantCatalog.bow,
      hemorrhage: { name: "Hemorrhage", tag: "Hem", max: 3, weight: 1, desc: "+1 bleed level per level (the bleed also lasts 1 turn longer at level 3)", apply: (d, l) => { d.bleed = (d.bleed || 0) + l; if (l >= 3) d.bleedTurns = (d.bleedTurns || 3) + 1; } },
    };
    enchantCatalog.bloodblade = { ...enchantCatalog.sword,
      bloodlust: { name: "Bloodlust", tag: "Blo", max: 1, weight: 1, desc: "+1 lifesteal per level (HP healed on every hit)", apply: (d, l) => { d.lifesteal = (d.lifesteal || 0) + l; } },
    };

    let activeEnchanter = null;

    function openEnchanter(tile) {
      activeEnchanter = tile;
      setMenu('enchant');
    }

    function enchantBase(name) { return itemData[name].baseName || name; }

    // Which enchant list an item uses (tool, sword, bow, armor, boots, book), or null if it can't be enchanted
    function enchantCategory(base) {
      const d = itemData[base];
      if (!d) return null;
      if (d.type === 'armor') return d.slot === 'feet' ? 'boots' : 'armor';
      if (d.type !== 'equipment') return null;
      if (d.slot === 'tool') return 'tool';
      if (d.spellbook) return 'book';
      if (d.slot === 'weapon') {
        if (d.blood === 'bow') return 'bloodbow';
        if (d.blood === 'blade') return 'bloodblade';
        return d.range ? 'bow' : 'sword';
      }
      return null;
    }

    function enchantTotal(name) {
      return Object.values(itemData[name].enchants || {}).reduce((a, b) => a + b, 0);
    }

    function enchantableNames() {
      return Object.keys(inventory).filter(n => {
        if (!(inventory[n] > 0) || !itemData[n]) return false;
        const base = enchantBase(n);
        return !!enchantCategory(base) && !!recipes.find(r => r.name === base);
      });
    }

    // The enchants this item can still roll (ones that aren't at their max level)
    function enchantPool(name) {
      const cat = enchantCatalog[enchantCategory(enchantBase(name))];
      const have = itemData[name].enchants || {};
      return Object.keys(cat).filter(id => (have[id] || 0) < cat[id].max);
    }

    // What the next enchant of this item costs, or null if it is full
    function enchantCost(name) {
      const total = enchantTotal(name);
      const recipe = recipes.find(r => r.name === enchantBase(name));
      if (!recipe || total >= maxEnchants) return null;
      const mult = Math.pow(enchantGrowth, total);
      const cost = { "Mana Stone": enchantBaseStones * mult };
      for (const [item, amt] of Object.entries(recipe.ingredients)) {
        if (item === 'Stick' || (itemData[item] && itemData[item].boss)) continue; // sticks and boss drops (cores, fangs) don't count
        cost[item] = (cost[item] || 0) + amt * mult;
      }
      return cost;
    }

    function canEnchant(name) {
      const cost = enchantCost(name);
      if (!cost || !(inventory[name] > 0) || enchantPool(name).length === 0) return false;
      return Object.entries(cost).every(([item, amt]) => (inventory[item] || 0) >= amt);
    }

    // The enchant this item will get next. Rolled once (weighted random) and remembered.
    function pendingEnchant(name) {
      if (enchantRolls[name]) return enchantRolls[name];
      const pool = enchantPool(name);
      if (pool.length === 0) return null;
      const cat = enchantCatalog[enchantCategory(enchantBase(name))];
      let r = Math.random() * pool.reduce((sum, id) => sum + (cat[id].weight || 3), 0);
      let pick = pool[pool.length - 1];
      for (const id of pool) {
        r -= cat[id].weight || 3;
        if (r < 0) { pick = id; break; }
      }
      enchantRolls[name] = pick;
      return pick;
    }

    // Creates the "<base> [tags]" item (once) with all its enchant levels applied
    function makeEnchanted(base, enchants) {
      const cat = enchantCatalog[enchantCategory(base)];
      const tags = [], lines = [];
      const d = { ...itemData[base], baseName: base, enchants: { ...enchants } };
      for (const id of Object.keys(cat)) {
        const l = enchants[id];
        if (!l) continue;
        cat[id].apply(d, l);
        tags.push(cat[id].tag + (cat[id].max > 1 ? l : ''));
        lines.push(`${cat[id].name}${cat[id].max > 1 ? ' ' + l : ''}`);
      }
      const name = `${base} [${tags.join(' ')}]`;
      d.description = `${itemData[base].description} Enchanted: ${lines.join(', ')}.`;
      itemData[name] = d;
      return name;
    }

    function enchantItem(name) {
      if (!canEnchant(name)) return;
      const base = enchantBase(name);
      const cat = enchantCatalog[enchantCategory(base)];
      const cost = enchantCost(name);
      const id = pendingEnchant(name);      // rolled BEFORE the undo snapshot, so undoing keeps the same roll
      const enchants = { ...(itemData[name].enchants || {}) };
      enchants[id] = (enchants[id] || 0) + 1;
      pushUndo(null);
      delete enchantRolls[name];            // this item gets a fresh roll next time
      for (const [item, amt] of Object.entries(cost)) inventory[item] -= amt;
      inventory[name]--;
      const newName = makeEnchanted(base, enchants);
      inventory[newName] = (inventory[newName] || 0) + 1;
      showMessage(`Enchanted: ${cat[id].name}!`);
      renderInventory();
      renderEnchant();
    }

    function renderEnchant() {
      document.getElementById('MaxEnchantsText').textContent = maxEnchants;
      document.getElementById('EnchantGrowthText').textContent = enchantGrowth;
      const box = document.getElementById('EnchantContent');
      box.innerHTML = '';
      const names = enchantableNames();
      if (names.length === 0) {
        box.textContent = 'You have no tools, weapons or armor in your inventory to enchant.';
        return;
      }
      names.forEach(n => {
        const base = enchantBase(n);
        const cat = enchantCatalog[enchantCategory(base)];
        const cost = enchantCost(n);
        const wrap = document.createElement('div');
        wrap.className = 'CraftRecipe';
        wrap.style.flexDirection = 'column';
        wrap.style.alignItems = 'stretch';
        const head = document.createElement('div');
        let html = `<b>${n}</b> x${inventory[n]} &mdash; enchants ${enchantTotal(n)} / ${maxEnchants}`;
        if (cost) {
          html += `<br>Next enchant needs ${Object.entries(cost).map(([item, amt]) => `${amt} ${item} (have ${inventory[item] || 0})`).join(', ')}`;
          html += `<br>Possible: ` + enchantPool(n).map(id => `<span title="${cat[id].desc}">${cat[id].name}</span>`).join(', ');
        } else {
          html += '<br>Fully enchanted';
        }
        head.innerHTML = html;
        wrap.appendChild(head);
        if (cost) {
          const btn = document.createElement('button');
          btn.textContent = 'Enchant (random)';
          btn.style.marginTop = '8px';
          btn.disabled = !canEnchant(n);
          btn.onclick = () => enchantItem(n);
          wrap.appendChild(btn);
        }
        box.appendChild(wrap);
      });
    }

    // --- Mobs ---
    // Stats a mob gets when it spawns, grown by how many nights have passed
    function scaledStats(typeName) {
      const t = mobTypes[typeName];
      const n = Math.max(0, nightNumber() - 1);
      const sc = t.scaling || {};
      const grow = (base, rate) => base + Math.floor((rate || 0) * n);
      let effect = null;
      if (t.effect) {
        const lvl = Math.floor(t.effect.level + (t.effect.levelPerNight || 0) * n);
        effect = { type: t.effect.type, duration: t.effect.duration, level: Math.min(t.effect.maxLevel || 99, lvl) };
      }
      return {
        maxHp: grow(t.hp, sc.hp),
        damage: grow(t.damage, sc.damage),
        maxStamina: grow(t.stamina, sc.stamina),
        range: Math.min(t.maxRange || 99, grow(t.range, sc.range)),
        heal: Math.min(t.maxHeal || 99, grow(t.heal, sc.heal)),
        effect,
      };
    }

    // The mob type's settings, with this mob's own scaled hp / damage / stamina
    function mobStats(m) {
      return { ...mobTypes[m.type], hp: m.maxHp, damage: m.damage, stamina: m.maxStamina, range: m.range, heal: m.heal };
    }

    // Mobs can be bigger than one tile (size 2 = a 2x2 block). (gx, gy) is the block's top-left tile.
    function mobTiles(m) {
      const n = m.size || 1, out = [];
      for (let dx = 0; dx < n; dx++) for (let dy = 0; dy < n; dy++) out.push([m.gx + dx, m.gy + dy]);
      return out;
    }

    // Every mob on this tile (any of a big mob's tiles counts). Flying mobs (bats) can share a tile with others.
    function mobsAt(gx, gy) {
      return mobs.filter(m => gx >= m.gx && gx < m.gx + (m.size || 1) && gy >= m.gy && gy < m.gy + (m.size || 1));
    }
    function batAt(gx, gy, except = null) {
      return mobs.some(m => m !== except && m.type === 'bat' && m.gx === gx && m.gy === gy);
    }
    // The mob you would hit on this tile: the one on the ground first, then a bat hovering over it
    function mobAt(gx, gy) {
      const all = mobsAt(gx, gy);
      return all.find(m => !m.flying) || all[0];
    }
    // Is there an enemy here? (ground mobs set tile.Enemy, bats don't, because they never block anything)
    function enemyOn(tile) {
      return tile.Enemy || mobsAt(tile.x / tileSize, tile.y / tileSize).length > 0;
    }

    function addMob(type, gx, gy) {
      if (type === 'bat' && batAt(gx, gy)) return false;
      // Drops are decided now, so killing a mob, undoing and killing it again gives the same loot
      const dropRolls = (mobTypes[type].drops || []).map(d => ({
        got: Math.random() < d.chance,
        n: d.min + Math.floor(Math.random() * (d.max - d.min + 1)),
      }));
      const st = scaledStats(type);
      mobs.push({ type, gx, gy, size: mobTypes[type].size || 1, flying: !!mobTypes[type].flying, hp: st.maxHp, maxHp: st.maxHp, damage: st.damage,
                  stamina: st.maxStamina, maxStamina: st.maxStamina, range: st.range, heal: st.heal, effect: st.effect, dropRolls });
      if (!mobs[mobs.length - 1].flying) mobTiles(mobs[mobs.length - 1]).forEach(([x, y]) => { getOrCreateTile(x, y).Enemy = true; }); // blocks player movement (bats don't)
      fixMobDefense(mobs[mobs.length - 1]);
      return true;
    }

    function setMobs(list) {
      list.forEach(fixMobDefense);
      mobs.forEach(m => { if (!m.flying) mobTiles(m).forEach(([x, y]) => { getOrCreateTile(x, y).Enemy = false; }); });
      mobs = list;
      mobs.forEach(m => { if (!m.flying) mobTiles(m).forEach(([x, y]) => { getOrCreateTile(x, y).Enemy = true; }); });
    }

    function clearMobs() { setMobs([]); }

    // A ranged weapon only works as ranged while you still have ammo for it
    // The arrow the bow would fire: the first ammo in its list that you own (Iron Arrow before Arrow)
    function currentAmmo() {
      const w = currentWeapon();
      if (!w || !w.range) return null;
      const list = Array.isArray(w.ammo) ? w.ammo : [w.ammo];
      return list.find(a => (inventory[a] || 0) > 0) || null;
    }

    function rangedReady() {
      return !!currentAmmo();
    }

    // A stat of the equipped weapon (vampiric, plunder, ...), 0 if it doesn't have it
    function weaponStat(stat) {
      return (equipped.weapon && itemData[equipped.weapon][stat]) || 0;
    }

    function weaponDamage() {
      const w = equipped.weapon && itemData[equipped.weapon];
      if (!w) return 1; // fists
      if (w.hpDamage) return Math.max(1, Math.floor(hp / w.hpDamage) + w.damage);
      if (w.range && !rangedReady()) return 1; // out of ammo: fists
      let dmg = w.damage || 1;
      const ammo = currentAmmo();
      if (ammo) dmg += (itemData[ammo].damage || 0) + sumEquipped('bowDamage'); // the arrow (and Ranger gear) adds damage
      return dmg;
    }

    function currentWeapon() { return equipped.weapon && itemData[equipped.weapon]; }

    // Can an arrow fly from the player to this tile without hitting something solid?
    function hasLineOfSight(tile,x,y) {
      const x0 = x / tileSize, y0 = y / tileSize;
      const x1 = tile.x / tileSize, y1 = tile.y / tileSize;
      const steps = Math.max(Math.abs(x1 - x0), Math.abs(y1 - y0)) * 4;
      for (let i = 1; i < steps; i++) {
        const gx = Math.round(x0 + (x1 - x0) * i / steps);
        const gy = Math.round(y0 + (y1 - y0) * i / steps);
        if ((gx === x0 && gy === y0) || (gx === x1 && gy === y1)) continue;
        const t = getOrCreateTile(gx, gy);
        if (!t.CanMoveTo && !isBuilding(t)) return false; // trees and rocks block arrows; buildings and mobs (t.Enemy) don't
      }
      return true;
    }

    // Ranger / Stalker set bonus: your first bow shot(s) each turn cost no stamina
    function freeShots() { // how many shots per turn are free, from the sets you are wearing
      return Math.max(0, ...Object.entries(setBonuses).filter(([n, b]) => b.freeShots && setActive(n)).map(([n, b]) => b.freeShots));
    }
    function shotIsFree() { return rangedReady() && shotsThisTurn < freeShots(); }
    function shotCost() { return shotIsFree() ? 0 : attackCost; }

    function canAttack(tile) {
      if (!enemyOn(tile) || stamina < shotCost()) return false;
      const w = currentWeapon();
      if (rangedReady()) { // ranged weapon with ammo: needs range and a clear line
        const dist = Math.abs(tile.x - PlayerX) / tileSize + Math.abs(tile.y - PlayerY) / tileSize;
        return dist <= w.range + sumEquipped('bowRange') && hasLineOfSight(tile,PlayerX,PlayerY);
      }
      return isAdjacentToPlayer(tile); // melee, or a bow with no arrows (fists)
    }

    // Makes an enemy bleed: it takes `level` damage at the start of every enemy turn for `turns` turns
    function applyBleed(mob, level, turns) {
      if (mobTypes[mob.type].immuneBleed) return;
      mob.bleed = { level: Math.max(mob.bleed ? mob.bleed.level : 0, level), turns: Math.max(mob.bleed ? mob.bleed.turns : 0, turns) };
    }

    function attackMob(tile) {
      const mob = mobAt(tile.x / tileSize, tile.y / tileSize);
      if (!mob) return;
      const before = mob.defense;
      pushUndo(null);
      const free = shotIsFree();            // Ranger / Stalker: a free shot costs no stamina and no arrow
      stamina -= shotCost();
      let dmg = weaponDamage();             // work out damage before the arrow is used up
      const ammo = currentAmmo();
      if (ammo) {
        if (!free) inventory[ammo]--;       // shooting uses an arrow
        shotsThisTurn++;
        const dist = Math.abs(tile.x - PlayerX) / tileSize + Math.abs(tile.y - PlayerY) / tileSize;
        if (dist >= 3) dmg += weaponStat('sniper'); // Sniper enchant: extra damage at range
      } else {
        dmg += effectLevel('frenzy');       // Blood Frenzy: melee hits deal more
      }
      Rawdmg = dmg;
      dmg -= Math.min(mob.defense, dmg);
      
      mob.defense = Math.max(0, mob.defense - (Rawdmg - dmg));
      
      mob.hp -= dmg;
      // Blood weapons: lifesteal heals you on every hit, and the Blood Bow's arrows make the target bleed
      const steal = weaponStat('lifesteal');
      if (steal > 0) hp = Math.min(maxHP, hp + steal);
      if (ammo && weaponStat('bleed') > 0 && mob.hp > 0) applyBleed(mob, weaponStat('bleed'), weaponStat('bleedTurns') || 3);
      if (mob.hp <= 0) {
        removeMob(mob);
        giveDrops(mob);
        hp = Math.min(maxHP, hp + weaponStat('vampiric')); // Vampiric enchant: heal on kill
      }
      renderInventory();
        if (mobs.includes(mob) && before > mob.defense) {
        showMessage(`Defense blocked ${before - mob.defense}` + (mob.defense > 0 ? ` (${mob.defense} left)` : ' and broke!'));
      }
      generateVisibleMap();
    }

    function removeMob(m) {
      if (!m.flying) mobTiles(m).forEach(([x, y]) => { getOrCreateTile(x, y).Enemy = false; });
      mobs = mobs.filter(x => x !== m);
    }

    // Boss triggers: 200 slime kills summon the Slime King, 200 other kills summon Dracula
    function spawnBoss(typeName, message) {
      const spot = findSpawnSpot(typeName);
      if (!spot) return false; // no room right now, it will be tried again
      addMob(typeName, spot[0], spot[1]);
      showMessage(message);
      return true;
    }
    function checkBossTriggers() {
      if (!defeatedBosses.slimeKing && slimeKills >= bossKillGoal && !mobs.some(m => m.type === 'slimeKing') && spawnBoss('slimeKing', 'So many slimes... the Slime King rises!')) slimeKills = 0;
      if (!defeatedBosses.dracula && otherKills >= bossKillGoal && !mobs.some(m => m.type === 'dracula') && spawnBoss('dracula', 'The bats go silent... Dracula rises!')) otherKills = 0;
    }

    function giveDrops(mob) {
      if (mobTypes[mob.type].boss) defeatedBosses[mob.type] = true;
      killCount++;
      if (mob.type === 'slime') slimeKills++;
      else if (!mobTypes[mob.type].boss && !mob.summoned) otherKills++; // bosses and Dracula's own bats don't count
      const got = [];
      (mobTypes[mob.type].drops || []).forEach((d, i) => {
        const roll = mob.dropRolls && mob.dropRolls[i];
        if (roll && roll.got) {
          const n = roll.n + (weaponStat('plunder') ? 1 : 0); // Plunder enchant: +1 of every drop
          inventory[d.item] = (inventory[d.item] || 0) + n;
          got.push(`${n} ${d.item}`);
        }
      });
      if (got.length) showMessage('Got ' + got.join(', '));
      renderInventory();
      if (!inEnemyPhase) checkBossTriggers();
    }

     const maxSpawnPath = aggroRange-10; // longest allowed walk from spawn point to player

    // Every tile this mob type could walk to you from, within maxSpawnPath steps
    function spawnArea(typeName) {
      const type = mobTypes[typeName];
      const pgx = PlayerX / tileSize, pgy = PlayerY / tileSize;
      const seen = new Map([[getTileKey(pgx, pgy), 0]]);
      const queue = [[pgx, pgy]];
      for (let i = 0; i < queue.length; i++) {
        const [x, y] = queue[i];
        const d = seen.get(getTileKey(x, y));
        if (d >= maxSpawnPath) continue;
        for (const [dx, dy] of [[1, 0], [-1, 0], [0, 1], [0, -1]]) {
          const nx = x + dx, ny = y + dy;
          const key = getTileKey(nx, ny);
          if (seen.has(key)) continue;
          const t = getOrCreateTile(nx, ny);
          const passable = t.CanMoveTo
            || (type.chopsTrees ? t.type === 'forest' : isBuilding(t)); // boars chop trees, others break buildings
          if (!passable) continue;
          seen.set(key, d + 1);
          queue.push([nx, ny]);
        }
      }
      return seen;
    }
        function findSpawnSpot(typeName) {
      const size = mobTypes[typeName].size || 1;
      // 2x2 mobs trample their way to you, and flyers don't care
      const area = (size > 1 || mobTypes[typeName].flying) ? null : spawnArea(typeName);
      const pgx = PlayerX / tileSize, pgy = PlayerY / tileSize;
      const cands = [];
      for (let gx = pgx - 9; gx <= pgx + 9; gx++) {
        for (let gy = pgy - 9; gy <= pgy + 9; gy++) {
          let ok = true, near = 99;
          for (let dx = 0; dx < size && ok; dx++) {
            for (let dy = 0; dy < size && ok; dy++) {
              const t = getOrCreateTile(gx + dx, gy + dy);
              if (t.type !== 'plain' || !t.CanMoveTo || t.Enemy || (typeName === 'bat' && batAt(gx + dx, gy + dy))) ok = false;
              near = Math.min(near, Math.max(Math.abs(gx + dx - pgx), Math.abs(gy + dy - pgy)));
            }
          }
          if (ok && near >= 3 && (!area || area.has(getTileKey(gx, gy)))) cands.push({ gx, gy, near });
        }
      }
      if (cands.length === 0) return null;
      const closest = Math.min(...cands.map(c => c.near));
      const best = cands.filter(c => c.near <= closest + 1);
      const pick = best[Math.floor(Math.random() * best.length)];
      return [pick.gx, pick.gy];
    }

    function spawnMob() {
      if (mobs.length >= maxMobs || Math.random() >= mobSpawnChance) return;
      const n = nightNumber();
      const table = [["slime", 0, slimeShare], ["bat", batStartNight, batShare], ["spider", spiderStartNight, spiderShare],
                     ["boar", boarStartNight, boarShare], ["wolf", wolfStartNight, wolfShare], ["skeleton", skeletonStartNight, skeletonShare]]
        .filter(([name, startNight]) => n >= startNight);
      let roll = Math.random() * table.reduce((sum, e) => sum + e[2], 0);
      let type = "slime";
      for (const [name, startNight, share] of table) {
        roll -= share;
        if (roll < 0) { type = name; break; }
      }
      const area = mobTypes[type].flying ? null : spawnArea(type); // bats fly over everything
      const pgx = PlayerX / tileSize;
      const pgy = PlayerY / tileSize;
      const range = spawnMaxDist * 2 + 1;
      for (let attempt = 0; attempt < 30; attempt++) {
        const gx = pgx + Math.floor(Math.random() * range) - spawnMaxDist;
        const gy = pgy + Math.floor(Math.random() * range) - spawnMaxDist;
        if (Math.max(Math.abs(gx - pgx), Math.abs(gy - pgy)) < spawnMinDist) continue;
        const tile = getOrCreateTile(gx, gy);
        if (!tile.CanMoveTo || tile.Enemy || (type === 'bat' && batAt(gx, gy))) continue;
        if (area && !area.has(getTileKey(gx, gy))) continue;
        if (!addMob(type, gx, gy)) continue;
        return;
      }
    }

    // --- Building value ---
    // What it costs a mob (in stamina) to step onto a tile on its way to the player.
    // Plain tiles cost moveCost. A building also has to be broken first, which costs
    // (attacks needed) x attackCost, plus the building's own pathValue.
    // Damaged buildings get cheaper, so mobs also like to go through the one they already hurt.
    // Mobs compare this against walking around, and take whichever route is cheapest.
    function enterCost(type, tile) {
      let cost = type.moveCost;
      if (isBuilding(tile)) {
        cost += Math.ceil(Math.max(tile.hp, 1) / type.damage) * type.attackCost + (tile.pathValue || 0);
      }
      return cost;
    }

    // Each mob spends its stamina: heal if it feels safe, otherwise chase, break crates and attack.
    // This only runs when a turn ends (never every frame), so a big aggro range doesn't cause lag.
    function moveMobs() {
    const charging = mobs.filter(m => m.charge);
    charging.forEach(m => { m.stun = 1; });
      // Once per enemy turn: boss growth (Slime King), bleeding, and Dracula calling his bats
      [...mobs].forEach(m => {
        if (!mobs.includes(m)) return;
        const t = mobTypes[m.type];
        m.age = (m.age || 0) + 1;
        if (t.grows) { // the Slime King: every turn he lives he is bigger and meaner
          m.maxHp += t.grows.hp;
          m.hp += t.grows.hp;
          if (m.age % t.grows.damageEvery === 0) m.damage += t.grows.damage;
        }
        if (m.bleed) {
          m.hp -= m.bleed.level;
          if (--m.bleed.turns <= 0) delete m.bleed;
          if (m.hp <= 0) { removeMob(m); giveDrops(m); return; }
        }
        if (t.summons) {
          const alive = mobs.filter(b => b.summoned).length;
          const pgx0 = PlayerX / tileSize, pgy0 = PlayerY / tileSize;
          for (let i = 0; i < t.summons.perTurn && alive + i < t.summons.max; i++) {
            for (let attempt = 0; attempt < 12; attempt++) {
              const gx = m.gx + Math.floor(Math.random() * 5) - 2, gy = m.gy + Math.floor(Math.random() * 5) - 2;
              if ((gx === pgx0 && gy === pgy0) || (gx === m.gx && gy === m.gy)) continue;
              if (!addMob(t.summons.type, gx, gy)) continue;
              mobs[mobs.length - 1].summoned = true; // his bats: they heal him and don't count as kills
              break;
            }
          }
        }
      });

      const pgx = PlayerX / tileSize;
      const pgy = PlayerY / tileSize;
      const dirs = [[1, 0], [-1, 0], [0, 1], [0, -1]];
      const keyOf = m => getTileKey(m.gx, m.gy);

      // Walking distance from the player to every tile (one flood fill shared by all mobs).
      // throughCrates: also count crates as walkable, because mobs can break them.
      function flood(throughCrates) {
        const dist = new Map([[getTileKey(pgx, pgy), 0]]);
        const queue = [[pgx, pgy]];
        for (let qi = 0; qi < queue.length; qi++) {
          const [x, y] = queue[qi];
          const d = dist.get(getTileKey(x, y));
          if (d >= aggroRange) continue;
          for (const [dx, dy] of dirs) {
            const nx = x + dx, ny = y + dy;
            const k = getTileKey(nx, ny);
            if (dist.has(k)) continue;
            const t = getOrCreateTile(nx, ny);
            if (!t.CanMoveTo && !(throughCrates && isBuilding(t))) continue;
            dist.set(k, d + 1);
            queue.push([nx, ny]);
          }
        }
        return dist;
      }

      let distOpen = flood(false); // paths that don't need breaking anything
      const hasBuildings = [...worldTiles.values()].some(isBuilding);

      // Cheapest-route map for one mob type: Dijkstra outward from the player where every
      // tile costs enterCost(). Buildings are walkable here, just expensive.
      // Each entry: { cost: stamina to reach the player, steps: number of tiles }.
      let wCache = {};
      function weightedFlood(type) { // type = mobStats(m)
        const maxCost = aggroRange * type.moveCost;
        const best = new Map([[getTileKey(pgx, pgy), { cost: 0, steps: 0 }]]);
        const buckets = [[[pgx, pgy]]]; // bucket c = tiles whose best cost is c
        for (let c = 0; c < buckets.length; c++) {
          const bucket = buckets[c];
          if (!bucket) continue;
          for (let i = 0; i < bucket.length; i++) {
            const [x, y] = bucket[i];
            const cur = best.get(getTileKey(x, y));
            if (cur.cost !== c) continue; // outdated entry
            const nc = c + enterCost(type, getOrCreateTile(x, y)); // cost of stepping onto this tile from a neighbour
            if (nc > maxCost) continue;
            for (const [dx, dy] of dirs) {
              const nx = x + dx, ny = y + dy;
              const t = getOrCreateTile(nx, ny);
              if (!t.CanMoveTo && !isBuilding(t)) continue;
              const nk = getTileKey(nx, ny);
              const old = best.get(nk);
              if (old && old.cost <= nc) continue;
              best.set(nk, { cost: nc, steps: cur.steps + 1 });
              (buckets[nc] = buckets[nc] || []).push([nx, ny]);
            }
          }
        }
        return best;
      }
      const wFor = m => { const key = m.type + ':' + m.damage; return wCache[key] || (wCache[key] = weightedFlood(mobStats(m))); };

      // Which way should this mob go?
      //  'open'  = walk around, never touching a building
      //  'break' = cheapest route goes through a building (cheaper than the way around, or the only way)
      //  null    = player is out of aggro range
      function routeOf(m) {
        const type = mobStats(m);
        const k = keyOf(m);
        const open = distOpen.get(k);
        const openCost = open === undefined ? Infinity : open * type.moveCost;
        if (hasBuildings) {
          const wm = wFor(m);
          const w = wm.get(k);
          if (w && w.cost < openCost) return { kind: 'break', d: w.steps, map: wm };
        }
        if (open !== undefined) return { kind: 'open', d: open };
        return null;
      }

      // Shortest walk to the nearest FREE tile next to the player, going around other mobs.
      // Returns the first step [x, y] of that walk, or undefined if every spot is taken.
      function stepTowardFreeSlot(m) {
        const start = keyOf(m);
        const prev = new Map([[start, null]]);
        const depth = new Map([[start, 0]]);
        const queue = [[m.gx, m.gy]];
        for (let qi = 0; qi < queue.length; qi++) {
          const [x, y] = queue[qi];
          const k = getTileKey(x, y);
          if (k !== start && distOpen.get(k) === 1) {
            let cur = k;
            while (prev.get(cur) !== start) cur = prev.get(cur);
            return cur.split(',').map(Number);
          }
          if (depth.get(k) >= 15) continue;
          for (const [dx, dy] of dirs) {
            const nx = x + dx, ny = y + dy;
            const nk = getTileKey(nx, ny);
            if (prev.has(nk) || !distOpen.has(nk) || distOpen.get(nk) === 0) continue; // not through the player
            const t = getOrCreateTile(nx, ny);
            if (!t.CanMoveTo || t.Enemy) continue; // other mobs are obstacles
            prev.set(nk, k);
            depth.set(nk, depth.get(k) + 1);
            queue.push([nx, ny]);
          }
        }
      }

      // Big mobs (2x2 giants) move and fight as one block. They search for the nearest spot where any of their
      // tiles touches the player, trample forests and rocks flat on the way (extra stamina each) and smash buildings.
      function actBig(m, type) {
        const n = m.size || 1;
        const footprint = (ax, ay) => {
          const out = [];
          for (let dx = 0; dx < n; dx++) for (let dy = 0; dy < n; dy++) out.push([ax + dx, ay + dy]);
          return out;
        };
        const touchesPlayer = (ax, ay) => footprint(ax, ay).some(([x, y]) => Math.abs(x - pgx) + Math.abs(y - pgy) === 1);
        const fits = (ax, ay) => footprint(ax, ay).every(([x, y]) => {
          if (x === pgx && y === pgy) return false;          // can't stand on the player
          const t = getOrCreateTile(x, y);
          if (type.chopsTrees && (t.type === 'rock' || isBuilding(t))) return false; // a Boar can only break trees
          return !t.Enemy || mobAt(x, y) === m;              // other mobs block it
        });
        // Breadth-first search over the block's top-left tile; returns the first step of the shortest walk.
        function nextStep() {
          const start = m.gx + ',' + m.gy;
          const prev = new Map([[start, null]]);
          const depth = new Map([[start, 0]]);
          const queue = [[m.gx, m.gy]];
          for (let qi = 0; qi < queue.length; qi++) {
            const [ax, ay] = queue[qi];
            const k = ax + ',' + ay;
            if (k !== start && touchesPlayer(ax, ay)) {
              let cur = k;
              while (prev.get(cur) !== start) cur = prev.get(cur);
              return cur.split(',').map(Number);
            }
            if (depth.get(k) >= 25) continue;
            for (const [dx, dy] of dirs) {
              const nx = ax + dx, ny = ay + dy, nk = nx + ',' + ny;
              if (prev.has(nk) || !fits(nx, ny)) continue;
              prev.set(nk, k);
              depth.set(nk, depth.get(k) + 1);
              queue.push([nx, ny]);
            }
          }
          // too far away for the search: lumber straight toward the player
          const sx = Math.sign(pgx - (m.gx + (n - 1) / 2)), sy = Math.sign(pgy - (m.gy + (n - 1) / 2));
          const tries = Math.abs(pgx - m.gx) > Math.abs(pgy - m.gy) ? [[sx, 0], [0, sy]] : [[0, sy], [sx, 0]];
          for (const [dx, dy] of tries) if ((dx || dy) && fits(m.gx + dx, m.gy + dy)) return [m.gx + dx, m.gy + dy];
          return null;
        }

        let worldChanged = false;
        while (m.stamina >= type.moveCost && !touchesPlayer(m.gx, m.gy)) {
          const next = nextStep();
          if (!next) break;
          const cells = footprint(next[0], next[1]).map(([x, y]) => getOrCreateTile(x, y));
          if (type.chopsTrees) { // trees in the way get chopped down first (so hiding in a forest doesn't work)
            const trees = cells.filter(t => t.type === 'forest');
            if (trees.length) {
              if (m.stamina < type.attackCost) break;
              m.stamina -= type.attackCost;
              trees.forEach(t => {
                t.maxHp = treeHp;
                t.hp = (t.hp === undefined ? treeHp : t.hp) - type.damage;
                if (t.hp <= 0) { t.type = 'plain'; t.CanMoveTo = true; delete t.hp; delete t.maxHp; worldChanged = true; }
              });
              continue;
            }
          }
          const buildings = cells.filter(isBuilding);
          if (buildings.length) { // buildings in the way get smashed first
            if (m.stamina < type.attackCost) break;
            m.stamina -= type.attackCost;
            buildings.forEach(b => { b.hp -= type.damage; if (b.hp <= 0) { b.type = 'plain'; b.CanMoveTo = true; worldChanged = true; } });
            continue;
          }
          const rubble = cells.filter(t => t.type === 'forest' || t.type === 'rock');
          const cost = type.moveCost + rubble.length; // +1 stamina for every tree or rock it flattens
          if (m.stamina < cost) break;
          m.stamina -= cost;
          rubble.forEach(t => { t.type = 'plain'; t.CanMoveTo = true; worldChanged = true; });
          mobTiles(m).forEach(([x, y]) => { getOrCreateTile(x, y).Enemy = false; });
          m.gx = next[0];
          m.gy = next[1];
          mobTiles(m).forEach(([x, y]) => { getOrCreateTile(x, y).Enemy = true; });
        }
        if (worldChanged) { distOpen = flood(false); wCache = {}; } // the other mobs may use the new gaps

        let attacked = false;
        while (touchesPlayer(m.gx, m.gy) && m.stamina >= type.attackCost) {
          m.stamina -= type.attackCost;
          totalDamage += type.damage;
          attacked = true;
          if (type.lifesteal) m.hp = Math.min(m.maxHp, m.hp + Math.ceil(type.damage * type.lifesteal));
        }
        if (attacked) {
          if (m.effect) hitEffects.push(m.effect);
          attackers.push(m.type);
        }
      }

      // Flying mobs (bats) ignore terrain and other mobs: they fly straight at you, bite, and heal from it.
      function actFly(m, type) {
        const dist = () => Math.abs(m.gx - pgx) + Math.abs(m.gy - pgy);
        while (m.stamina >= type.moveCost && dist() > type.range) {
          const dx = pgx - m.gx, dy = pgy - m.gy;
          const xFirst = Math.abs(dx) >= Math.abs(dy);
          const steps = xFirst
            ? [[Math.sign(dx), 0], [0, Math.sign(dy)]]
            : [[0, Math.sign(dy)], [Math.sign(dx), 0]];
          const step = steps.find(([sx, sy]) => (sx || sy) && !batAt(m.gx + sx, m.gy + sy, m));
          if (!step) break;
          m.gx += step[0];
          m.gy += step[1];
          m.stamina -= type.moveCost;
        }
        let attacked = false;
        while (dist() <= type.range && m.stamina >= type.attackCost) {
          m.stamina -= type.attackCost;
          totalDamage += type.damage;
          attacked = true;
          if (type.lifesteal) m.hp = Math.min(m.maxHp, m.hp + Math.ceil(type.damage * type.lifesteal));
        }
        if (attacked) {
          attackers.push(m.type);
          if (m.summoned) bossFeed += mobTypes.dracula.feedsOnBats; // each of Dracula's bats that bites feeds him once per turn
        }
      }

      let totalDamage = 0;
      let bossFeed = 0; // healing Dracula gets from the hits his bats landed this turn
      const hitEffects = []; // effects from mobs that attacked this turn
      const attackers = [];  // which kinds of mob attacked this turn (for "killed by")
      const startRoutes = new Map(mobs.map(m => { const r = ((m.size || 1) > 1 || m.flying || mobTypes[m.type].chopsTrees) ? { d: 0 } : routeOf(m); return [m, r ? r.d : Infinity]; }));
      [...mobs].sort((a, b) => {
        const da = startRoutes.get(a), db = startRoutes.get(b);
        return da === db ? 0 : (da < db ? -1 : 1);
      }).forEach(m => {
        const type = mobStats(m); // this mob's own scaled stats
        if (m.stun > 0) { m.stun--; m.stamina = type.stamina; return; } // frozen (Frostbite): skips its whole turn
        if ((m.size || 1) > 1 || type.chopsTrees) { actBig(m, type); m.stamina = type.stamina; return; } // giants and boars: block / tree-breaking movement
        if (m.flying) { actFly(m, type); m.stamina = type.stamina; return; } // bats fly straight at you
        const route = routeOf(m);

        // Out of aggro range for a full day (24 turns in a row): despawn
        if (route) {
          m.away = 0;
        } else {
          m.away = (m.away || 0) + 1;
          if (m.away >= despawnAfterTurns) { removeMob(m); return; }
        }

        const dist = route ? route.d : Infinity;
        if (type.heal > 0 && dist > type.safeDistance && m.hp < type.hp && m.stamina >= type.healCost) {
          // Far from the player and hurt: rest and heal
          m.stamina -= type.healCost;
          m.hp = Math.min(type.hp, m.hp + type.heal);
        } else if (route) {
          // Walk toward the player, spending stamina per tile
          while (m.stamina >= type.moveCost) {
            const r = routeOf(m); // re-check every step: a building may just have broken
            if (!r || r.d <= type.range) break; // lost the player, or already next to them
            let next;
            if (r.kind === 'open') {
              // Go around other mobs to the nearest free spot next to the player
              next = stepTowardFreeSlot(m);
            } else {
              // Follow the cheapest route (through a building): pick the neighbour that lies on it
              const here = r.map.get(keyOf(m));
              next = dirs
                .map(([dx, dy]) => [m.gx + dx, m.gy + dy])
                .find(([nx, ny]) => {
                  const w = r.map.get(getTileKey(nx, ny));
                  const t = getOrCreateTile(nx, ny);
                  return !!w && !t.Enemy && w.cost + enterCost(type, t) === here.cost;
                });
            }
            if (!next) break; // every spot next to the player is taken
            const nextTile = getOrCreateTile(next[0], next[1]);

            if (isBuilding(nextTile)) {
              // A building is in the way: attack it instead of walking
              if (m.stamina < type.attackCost) break;
              m.stamina -= type.attackCost;
              nextTile.hp -= type.damage;
              if (nextTile.hp <= 0) {
                nextTile.type = 'plain';
                nextTile.CanMoveTo = true;
                distOpen = flood(false); // a new way through exists now
                wCache = {};
              }
              continue;
            }

            m.stamina -= type.moveCost;
            getOrCreateTile(m.gx, m.gy).Enemy = false;
            m.gx = next[0];
            m.gy = next[1];
            getOrCreateTile(m.gx, m.gy).Enemy = true;
          }
          // Attack while next to the player, spending stamina per attack
          const playerTile = { x: PlayerX, y: PlayerY };
          const canSee = hasLineOfSight(playerTile, m.gx * tileSize, m.gy * tileSize);
          const endRoute = routeOf(m);
          let attacked = false;
          while (canSee && endRoute && endRoute.d <= type.range && m.stamina >= type.attackCost) {
            m.stamina -= type.attackCost;
            totalDamage += type.damage;
            attacked = true;
            if (type.lifesteal) m.hp = Math.min(m.maxHp, m.hp + Math.ceil(type.damage * type.lifesteal)); // Dracula
          }
          if (attacked && m.effect) hitEffects.push(m.effect);
          if (attacked) attackers.push(m.type);
        }
        m.stamina = type.stamina; // refill for next turn
      });

      if (bossFeed > 0) mobs.filter(d => d.type === 'dracula').forEach(d => { d.hp = Math.min(d.maxHp, d.hp + bossFeed); });

      if (totalDamage > 0) {
        const blocked = Math.min(totalDamage, totalDefense());
        const taken = totalDamage - blocked;
        hp -= taken;
        if (taken > 0) lastHitBy = [...new Set(attackers)];
        if (taken > 0) {
          let text = `Enemies hit you for ${taken}` + (blocked ? ` (armor blocked ${blocked})` : '') + '!';
          // effects only land if some damage got through your armor
          hitEffects.forEach(e => addEffect(e.type, e.level, e.duration));
          if (hitEffects.length) text += ' ' + [...new Set(hitEffects.map(e => effectTypes[e.type].name))].join(', ') + '!';
          showMessage(text);
        }
        else showMessage(`Your armor blocked ${blocked} damage!`);
      }
      resolveCharges(charging);
    }

    function playerDies() {
      if (screenMode === 'gameover') return; // already dead
      hp = 0;
      try { localStorage.removeItem(SAVE_KEY); } catch (e) {} // death is final: the save is deleted
      showEndScreen('gameover');
    }

    function runMobTurn() {
      inEnemyPhase = true;
      moveMobs();
      inEnemyPhase = false;
      mobs.forEach(m => { m.defense = m.maxDefense; });
      checkBossTriggers();
      if (!isDaytime()) spawnMob(); // mobs only spawn at night
      if (hp <= 0) playerDies();
    }

    function drawMobs(cameraX, cameraY) {
      ctx.fillStyle = 'rgba(255, 30, 0, 0.55)';
        mobs.forEach(m => (m.charge || []).forEach(([x, y]) => {
        ctx.fillRect(x * tileSize - cameraX + canvas.width / 2 + 3,y * tileSize - cameraY + canvas.height / 2 + 3, tileSize - 6, tileSize - 6);
      }));
      mobs.forEach(m => {
        const sx = m.gx * tileSize - cameraX + canvas.width / 2;
        const sy = m.gy * tileSize - cameraY + canvas.height / 2;
        const cx = sx + tileSize / 2;
        const cy = sy + tileSize / 2 + 4;
        if (m.type === 'slime') {
          ctx.fillStyle = 'rgba(0,200,50,1)';
          ctx.beginPath();
          ctx.ellipse(cx, cy, 15, 12, 0, 0, Math.PI * 2);
          ctx.fill();
        } else
        if (m.type === 'spider') {
          ctx.strokeStyle = '#222';
          ctx.lineWidth = 2;
          for (const side of [-1, 1]) {
            for (const o of [-8, -2, 4, 10]) {
              ctx.beginPath();
              ctx.moveTo(cx, cy + o * 0.5);
              ctx.lineTo(cx + side * 20, cy + o);
              ctx.stroke();
            }
          }
          ctx.strokeStyle = 'black';
          ctx.lineWidth = 1;
          ctx.fillStyle = '#2b2b2b';
          ctx.beginPath();
          ctx.ellipse(cx, cy, 13, 11, 0, 0, Math.PI * 2);
          ctx.fill();
          ctx.fillStyle = 'red';
          ctx.fillRect(cx - 6, cy - 5, 4, 4);
          ctx.fillRect(cx + 2, cy - 5, 4, 4);
        } if (m.type === 'bat') {
          ctx.fillStyle = '#222';
          ctx.beginPath();
          ctx.moveTo(cx - 15, cy);
          ctx.lineTo(cx - 5, cy - 10);
          ctx.lineTo(cx + 5, cy - 10);
          ctx.lineTo(cx + 15, cy);
          ctx.lineTo(cx + 5, cy + 10);
          ctx.lineTo(cx - 5, cy + 10);
          ctx.closePath();
          ctx.fill();
        } if (m.type === 'wolf') {
          ctx.fillStyle = '#444';
          ctx.beginPath();
          ctx.ellipse(cx, cy, 15, 10, 0, 0, Math.PI * 2);
          ctx.fill();
          ctx.fillStyle = '#222';
          ctx.beginPath();
          ctx.ellipse(cx + 5, cy - 5, 5, 3, 0, 0, Math.PI * 2);
          ctx.fill();
        } if (m.type === 'skeleton') {
          ctx.fillStyle = '#eee';
          ctx.beginPath();
          ctx.ellipse(cx, cy, 10, 12, 0, 0, Math.PI * 2);
          ctx.fill();
          ctx.fillStyle = '#222';
          ctx.fillRect(cx - 3, cy - 4, 2, 2);
          ctx.fillRect(cx + 1, cy - 4, 2, 2);
        }
        if (m.type === 'Tymcio') {
          ctx.fillStyle = '#ff00ff';
          ctx.beginPath();
          ctx.ellipse(cx, cy, 15, 12, 0, 0, Math.PI * 2);
          ctx.fill();
        }

        if (m.type === 'boar') {
          ctx.fillStyle = '#7a4b2a';                       // body
          ctx.beginPath();
          ctx.ellipse(cx, cy, 16, 11, 0, 0, Math.PI * 2);
          ctx.fill();
          ctx.fillStyle = '#eee';                          // tusks
          ctx.fillRect(cx + 11, cy - 3, 6, 3);
          ctx.fillRect(cx + 11, cy + 3, 6, 3);
          ctx.fillStyle = '#222';
          ctx.fillRect(cx + 4, cy - 6, 3, 3);
        }

        if (m.type === 'dracula') {
          ctx.fillStyle = '#2a0a2e';                       // cape
          ctx.beginPath();
          ctx.moveTo(cx - 19, cy + 17);
          ctx.lineTo(cx, cy - 14);
          ctx.lineTo(cx + 19, cy + 17);
          ctx.closePath();
          ctx.fill();
          ctx.fillStyle = '#e8d8c8';                       // face
          ctx.beginPath();
          ctx.arc(cx, cy - 8, 8, 0, Math.PI * 2);
          ctx.fill();
          ctx.fillStyle = '#d01818';                       // eyes
          ctx.fillRect(cx - 5, cy - 10, 3, 3);
          ctx.fillRect(cx + 2, cy - 10, 3, 3);
          ctx.fillStyle = '#fff';                          // fangs
          ctx.fillRect(cx - 3, cy - 3, 2, 4);
          ctx.fillRect(cx + 1, cy - 3, 2, 4);
        }

        if (m.type === 'slimeKing') { // 2x2 block
          const w = tileSize * (m.size || 2);
          ctx.fillStyle = 'rgba(0, 170, 60, 0.95)';        // body
          ctx.beginPath();
          ctx.ellipse(sx + w / 2, sy + w / 2 + 12, w / 2 - 4, w / 2 - 16, 0, 0, Math.PI * 2);
          ctx.fill();
          ctx.fillStyle = '#ffd700';                       // crown
          ctx.beginPath();
          ctx.moveTo(sx + w / 2 - 22, sy + 30);
          ctx.lineTo(sx + w / 2 - 22, sy + 12);
          ctx.lineTo(sx + w / 2 - 11, sy + 22);
          ctx.lineTo(sx + w / 2, sy + 8);
          ctx.lineTo(sx + w / 2 + 11, sy + 22);
          ctx.lineTo(sx + w / 2 + 22, sy + 12);
          ctx.lineTo(sx + w / 2 + 22, sy + 30);
          ctx.closePath();
          ctx.fill();
          ctx.fillStyle = '#111';                          // eyes
          ctx.fillRect(sx + w / 2 - 14, sy + 44, 7, 7);
          ctx.fillRect(sx + w / 2 + 7, sy + 44, 7, 7);
        }

        if (m.type === 'giant') { // 2x2 block
          const w = tileSize * (m.size || 2);
          ctx.fillStyle = '#6b4a2f';                       // body
          ctx.beginPath();
          ctx.ellipse(sx + w / 2, sy + w / 2 + 8, w / 2 - 6, w / 2 - 10, 0, 0, Math.PI * 2);
          ctx.fill();
          ctx.fillStyle = '#8a6a4a';                       // head
          ctx.beginPath();
          ctx.arc(sx + w / 2, sy + 30, 20, 0, Math.PI * 2);
          ctx.fill();
          ctx.fillStyle = '#ffdd55';                       // eyes
          ctx.fillRect(sx + w / 2 - 11, sy + 26, 7, 7);
          ctx.fillRect(sx + w / 2 + 4, sy + 26, 7, 7);
          ctx.fillStyle = '#ff8a1f';                       // the glowing core in its chest
          ctx.beginPath();
          ctx.arc(sx + w / 2, sy + w / 2 + 14, 9, 0, Math.PI * 2);
          ctx.fill();
        }

        if (m.stun > 0) { // frozen: icy blue overlay
          ctx.fillStyle = 'rgba(140, 210, 255, 0.55)';
          ctx.beginPath();
          ctx.arc(cx, cy, 20, 0, Math.PI * 2);
          ctx.fill();
        }

        if (m.bleed) { // bleeding: a red drop in the corner
          ctx.fillStyle = '#d01818';
          ctx.beginPath();
          ctx.arc(sx + tileSize * (m.size || 1) - 10, sy + 16, 5, 0, Math.PI * 2);
          ctx.fill();
        }

        const barW = tileSize * (m.size || 1) - 10;
        ctx.fillStyle = 'red';
        ctx.fillRect(sx + 5, sy + 3, barW, 5);
        ctx.fillStyle = 'lime';
        ctx.fillRect(sx + 5, sy + 3, barW * m.hp / m.maxHp, 5);
      });
      mobs.forEach(m => {
        if (!(m.maxDefense > 0)) return;
        const size = tileSize * (m.size || 1);
        drawShield(m.gx * tileSize - cameraX + canvas.width / 2 + size - 11,
        m.gy * tileSize - cameraY + canvas.height / 2 + size - 13, m.defense);
      });
    }
    
function fixMobDefense(m) {
  const base = mobTypes[m.type].defense || 0;
  if (!Number.isFinite(m.maxDefense)) m.maxDefense = base;
  if (!Number.isFinite(m.defense)) m.defense = m.maxDefense;
  if (!Number.isFinite(m.hp)) m.hp = m.maxHp;
}
 

 

 
// Shield with the defense left. Blue = blocking, grey with a crack = broken.
function drawShield(x, y, value) {
  ctx.save();
  ctx.beginPath();
  ctx.moveTo(x - 9, y - 10);
  ctx.lineTo(x + 9, y - 10);
  ctx.lineTo(x + 9, y);
  ctx.quadraticCurveTo(x + 8, y + 7, x, y + 11);
  ctx.quadraticCurveTo(x - 8, y + 7, x - 9, y);
  ctx.closePath();
  ctx.fillStyle = value > 0 ? '#2f6fd6' : '#666';
  ctx.fill();
  ctx.strokeStyle = 'white';
  ctx.lineWidth = 1.5;
  ctx.stroke();
  if (value > 0) {
    ctx.fillStyle = 'white';
    ctx.font = 'bold 12px sans-serif';
    ctx.textAlign = 'center';
    ctx.textBaseline = 'middle';
    ctx.fillText(value, x, y - 1);
  } else {
    ctx.beginPath();
    ctx.moveTo(x + 2, y - 10);
    ctx.lineTo(x - 3, y - 2);
    ctx.lineTo(x + 3, y + 2);
    ctx.lineTo(x - 1, y + 10);
    ctx.stroke();
  }
  ctx.restore();
}
 

 

 function drawRadar() {
      if (screenMode !== 'playing') return;
      const camX = PlayerX + cameraOffsetX, camY = PlayerY + cameraOffsetY;
      const pgx = PlayerX / tileSize, pgy = PlayerY / tileSize;
      ctx.save();
      ctx.font = 'bold 12px sans-serif';
      ctx.textAlign = 'center';
      ctx.textBaseline = 'middle';
      mobs.forEach(m => {
        const size = m.size || 1;
        // distance in tiles from the mob's closest tile
        const dist = Math.min(...mobTiles(m).map(([x, y]) => Math.abs(x - pgx) + Math.abs(y - pgy)));
        const type = mobTypes[m.type];
        const needed = Math.max(0, dist - m.range) * type.moveCost + type.attackCost;
        const danger = !(m.stun > 0) && m.maxStamina >= needed;

        const x = (m.gx + size / 2) * tileSize - camX + canvas.width / 2;
        const y = (m.gy + size / 2) * tileSize - camY + canvas.height / 2;
        const off = x < 0 || x > canvas.width || y < 0 || y > canvas.height;

        let text = (danger ? '! ' : '') + (type.name || m.type.charAt(0).toUpperCase() + m.type.slice(1));
        if (off) text += ' ' + dist;
        const w = ctx.measureText(text).width + 10;

        // keep the label on screen, clear of the HUD and buttons
        const lx = Math.min(Math.max(x, w / 2 + 4), canvas.width - w / 2 - 4);
        const ly = off ? Math.min(Math.max(y, 110), canvas.height - 130) : y + size * tileSize / 2 - 6;

        ctx.fillStyle = danger ? '#c62828' : 'rgba(0, 0, 0, 0.75)';
        ctx.fillRect(lx - w / 2, ly - 8, w, 16);
        ctx.fillStyle = 'white';
        ctx.fillText(text, lx, ly);
      });
      ctx.restore();
    }
    const bossCharges = {
  giant:     { name: "Ground Smash", trigger: 2, mult: 2,   hits: (dx, dy) => Math.max(dx, dy) <= 2 },
  slimeKing: { name: "Goo Wave",     trigger: 4, mult: 2,   hits: (dx, dy) => (!dx || !dy) && dx + dy <= 4 },
  dracula:   { name: "Blood Nova",   trigger: 6, mult: 2,   hits: (dx, dy, px, py) => px <= 1 && py <= 1 },
  Tymcio:    { name: "Judgement",    trigger: 6, mult: 1.5, hits: (dx, dy) => (!dx || !dy) && dx + dy <= 6 },
};
const chargeCooldown = 2;

function bodyOffset(m, x, y) {
  const s = (m.size || 1) - 1;
  return [Math.max(m.gx - x, x - m.gx - s, 0), Math.max(m.gy - y, y - m.gy - s, 0)];
}

function chargeTiles(m, atk) {
  const pgx = PlayerX / tileSize, pgy = PlayerY / tileSize, out = [];
  for (let x = m.gx - 8; x <= m.gx + 9; x++) {
    for (let y = m.gy - 8; y <= m.gy + 9; y++) {
      const [dx, dy] = bodyOffset(m, x, y);
      if ((dx || dy) && atk.hits(dx, dy, Math.abs(x - pgx), Math.abs(y - pgy))) out.push([x, y]);
    }
  }
  return out;
}

itemData["Giant Gauntlet"] = { type: "equipment", slot: "weapon", damage: 0, hpDamage: 5,
  description: "Weapon: deals 1 damage for every 5 HP you currently have (minimum 1)." };
itemData["Giant Core"].boss = true;
    function resolveCharges(charging) {
  const pgx = PlayerX / tileSize, pgy = PlayerY / tileSize;
  charging.filter(m => mobs.includes(m)).forEach(m => {
    const atk = bossCharges[m.type];
    const dmg = Math.floor(m.damage * atk.mult);
    m.charge.forEach(([x, y]) => {
      const t = getOrCreateTile(x, y);
      if (isBuilding(t) && (t.hp -= dmg) <= 0) { t.type = 'plain'; t.CanMoveTo = true; }
    });
    if (m.charge.some(([x, y]) => x === pgx && y === pgy)) {
      const taken = Math.max(0, dmg - totalDefense());
      hp -= taken;
      if (taken > 0) lastHitBy = [m.type];
      showMessage(`${atk.name} hits you for ${taken}!`);
    } else showMessage(`You dodged ${atk.name}!`);
    delete m.charge;
    m.chargeWait = chargeCooldown;
  });

  mobs.forEach(m => {
    const atk = bossCharges[m.type];
    if (!atk || charging.includes(m)) return;
    if (m.chargeWait > 0) { m.chargeWait--; return; }
    if (Math.max(...bodyOffset(m, pgx, pgy)) > atk.trigger) return;
    m.charge = chargeTiles(m, atk);
    showMessage(`${mobTypes[m.type].name} is charging ${atk.name}! Get off the red tiles!`);
  });
}


        // --- Undo (only undoes actions from the current turn) ---
    let undoStack = [];

    function pushUndo(tileChange) {
      undoStack.push({
        PlayerX, PlayerY, stamina, hp, mana, minedThisTurn, shotsThisTurn, wingUsed,
        defeatedBosses: { ...defeatedBosses },
        spellLevels: { ...spellLevels },
        enchantRolls: { ...enchantRolls },
        effects: effects.map(e => ({ ...e })),
        inventory: { ...inventory },
        equipped: { ...equipped },
        mobs: mobs.map(m => ({ ...m })),
        tileChange, // { tile, type, CanMoveTo } if a tile was mined
      });
    }

    function undo() {
      const state = undoStack.pop();
      if (!state) return;
      PlayerX = state.PlayerX;
      PlayerY = state.PlayerY;
      stamina = state.stamina;
      hp = state.hp;
      mana = state.mana;
      minedThisTurn = state.minedThisTurn;
      shotsThisTurn = state.shotsThisTurn;
      wingUsed = state.wingUsed;
      defeatedBosses = state.defeatedBosses;
      spellLevels = state.spellLevels;
      enchantRolls = state.enchantRolls;
      effects = state.effects;
      inventory = state.inventory;
      equipped = state.equipped;
      setMobs(state.mobs);
      if (state.tileChange) {
        state.tileChange.tile.type = state.tileChange.type;
        state.tileChange.tile.CanMoveTo = state.tileChange.CanMoveTo;
        if (state.tileChange.props) Object.assign(state.tileChange.tile, state.tileChange.props);
      }
      renderInventory();
      renderCrafting();
      generateVisibleMap();
    }

    function endTurn() {
      SpellSickness = 0;
      stamina = maxStamina;
      mana = Math.min(maxMana(), mana + manaRegen + sumEquipped('manaRegen'));
      minedThisTurn = false;
      shotsThisTurn = 0;
      wingUsed = false;
      if (healcd > 0){
        healcd -= 1;
      }
      
      // Healing is paid for with stamina: a hurt player starts the turn with less
      if (hp < maxHP  ) { // heal every 6 hours
        if (healcd === 0){
          hp++;
        
        healcd = 6;
        }
        stamina -= 1; // stamina is spent healing
      }
      undoStack = []; // can't undo across turns
      hour++;
      finishSmelting();
      if (hour >= 24) { hour = 0; day++; }
      
      runMobTurn();
      // Effects tick at the start of your new turn (a Drain that just hit you already costs stamina now)
      const notes = tickEffects();
      if (notes.length) showMessage((Date.now() < messageUntil ? message + ' | ' : '') + notes.join(', '));
      if (hp <= 0) playerDies(); // bleeding can kill
      renderInventory(); // refresh Use buttons for the new stamina
      generateVisibleMap();
      if (screenMode === 'playing') saveGame(); // autosave after every turn (not when you just died)
    }

    // --- Crafting ---
    // ingredients: what gets used up, amount: how many you get
    let recipes = [
      { name: "Plank",        ingredients: { Wood: 1 },            amount: 2 },
      { name: "Stick",        ingredients: { Plank: 1 },           amount: 2 },
      { name: "Wooden Crate", ingredients: { Plank: 4 },           amount: 1 },
      { name: "Wooden Sword", ingredients: { Plank: 2, Stick: 1 }, amount: 1 },
      { name: "Wooden Axe",   ingredients: { Plank: 3, Stick: 2 }, amount: 1 },
      { name: "Stone Axe",    ingredients: { Stone: 3, Stick: 2 }, amount: 1 },
      { name: "Stone Sword",  ingredients: { Stone: 2, Stick: 1 }, amount: 1 },
      { name: "Gel Salve",    ingredients: { "Slime Gel": 2 },     amount: 1 },
      { name: "Bow",          ingredients: { Stick: 3, "Spider Silk": 4 }, amount: 1 },
      { name: "Bone Bow",     ingredients: { "Bone": 5, "Spider Silk": 4 }, amount: 1 },
      { name: "Arrow",        ingredients: { "Slime Gel": 1, Stone: 1, Stick: 1 }, amount: 4 },
      { name: "Furnace",      ingredients: { Stone: 6 },           amount: 1 },
      { name: "Iron Axe",     ingredients: { "Iron Ingot": 3, Stick: 2 }, amount: 1 },
      { name: "Iron Sword",   ingredients: { "Iron Ingot": 2, Stick: 1 }, amount: 1 },
      { name: "Iron Helmet",  ingredients: { "Iron Ingot": 3 },    amount: 1 },
      { name: "Iron Chestplate", ingredients: { "Iron Ingot": 5 }, amount: 1 },
      { name: "Iron Boots",   ingredients: { "Iron Ingot": 4 },    amount: 1 },
      { name: "Reinforced Crate", ingredients: { Plank: 2, "Spider Silk": 2 }, amount: 1 },
      { name: "Iron Arrow",   ingredients: { "Iron Ingot": 1, Stick: 1, "Spider Silk": 1 }, amount: 4 },
      { name: "Boots of Swiftness", ingredients: { Leather: 4, "Spider Silk": 2 }, amount: 1 },
      { name: "Spell Book",   ingredients: { "Mana Stone": 3, Plank: 4 }, amount: 1 },
      { name: "Arcane Staff", ingredients: { Plank: 4, "Mana Stone": 5, Diamond: 1 }, amount: 1 },
      { name: "Mage Hood",    ingredients: { Leather: 3, "Mana Stone": 2 }, amount: 1 },
      { name: "Mage Robe",    ingredients: { Leather: 5, "Mana Stone": 4 }, amount: 1 },
      { name: "Mage Boots",   ingredients: { Leather: 4, "Mana Stone": 3 }, amount: 1 },
      { name: "Arcane Hood",  ingredients: { Leather: 3, "Mana Stone": 5, Diamond: 1 }, amount: 1 },
      { name: "Arcane Robe",  ingredients: { Leather: 5, "Mana Stone": 8, Diamond: 2 }, amount: 1 },
      { name: "Arcane Boots", ingredients: { Leather: 4, "Mana Stone": 4, Diamond: 1 }, amount: 1 },
      { name: "Diamond Axe",      ingredients: { Diamond: 3, Stick: 2 }, amount: 1 },
      { name: "Diamond Sword",    ingredients: { Diamond: 2, Stick: 1 }, amount: 1 },
      { name: "Diamond Helmet",   ingredients: { Diamond: 2 }, amount: 1 },
      { name: "Diamond Chestplate", ingredients: { Diamond: 3 }, amount: 1 },
      { name: "Diamond Boots",   ingredients: { Diamond: 2 }, amount: 1 },
      { name: "Stalker Hood",     ingredients: { Leather: 4, "Spider Silk": 4, Diamond: 1 }, amount: 1 },
      { name: "Stalker Tunic",    ingredients: { Leather: 6, "Spider Silk": 6, Diamond: 2 }, amount: 1 },
      { name: "Stalker Boots",    ingredients: { Leather: 5, "Spider Silk": 4, Diamond: 1 }, amount: 1 },
      { name: "Ranger Hood",      ingredients: { Leather: 3, "Spider Silk": 3 }, amount: 1 },
      { name: "Ranger Tunic",     ingredients: { Leather: 5, "Spider Silk": 4 }, amount: 1 },
      { name: "Ranger Boots",     ingredients: { Leather: 4, "Spider Silk": 3 }, amount: 1 },
      { name: "Pressurizer",      ingredients: { Stone: 6, "Iron Ingot": 5 }, amount: 1 },
      { name: "Arcane Table",     ingredients: { Plank: 4, Stone: 6, "Mana Stone": 5 }, amount: 1 },
      { name: "Giant Horn",      ingredients: { Bone: 8, Leather: 3, "Mana Stone": 5 }, amount: 1 },
      { name: "Titan Chestplate", ingredients: { "Giant Core": 1, Leather: 4,"Iron Ingot": 5 }, amount: 1 },
      { name: "Gel Crown",        ingredients: { "Slime Gel": 50 }, amount: 1 },
      { name: "Bat Wings",        ingredients: { "Bat Wing": 6, Leather: 2 }, amount: 1 },
      { name: "Blood Bow",        ingredients: { "Vampire Fang": 1, "Spider Silk": 6, "Bat Wing": 4 }, amount: 1 },
      { name: "Blood Blade",      ingredients: { "Vampire Fang": 1, Diamond: 2, "Bat Wing": 4 }, amount: 1 },
      // variable recipes: 1 Slime Core + any amount of Slime Gel (at least `min`). The armor scales with the gel.
      { name: "Slime Helmet",     ingredients: { "Slime Core": 1 }, amount: 1, variable: { item: "Slime Gel", min: slimeArmorMinGel } },
      { name: "Slime Chestplate", ingredients: { "Slime Core": 1 }, amount: 1, variable: { item: "Slime Gel", min: slimeArmorMinGel } },
      { name: "Slime Boots",      ingredients: { "Slime Core": 1 }, amount: 1, variable: { item: "Slime Gel", min: slimeArmorMinGel } },
      { name: "Enchanting Table", ingredients: { Plank: 4, Stone: 4, "Mana Stone": 3 }, amount: 1 },
      { name: "Giant Gauntlet", ingredients: { "Giant Core": 1, "Iron Ingot": 3 }, amount: 1 },
      { name: "Blood Chalice", ingredients: { "Bat Wing": 10, "Iron Ingot": 3, "Mana Stone": 5 }, amount: 1 },
      { name: "Tymcio's Idol", ingredients: { Diamond: 5, "Mana Stone": 20, "Giant Core": 1 }, amount: 1 },
    ];
    const selectedResources = new Set();

    // How many copies you could craft right now with what you have
    function maxCraftable(recipe) {
      return Math.min(...Object.entries(recipe.ingredients).map(([item, amt]) => Math.floor((inventory[item] || 0) / amt)));
    }
    function canCraft(recipe) { return !recipe.variable && maxCraftable(recipe) >= 1; }

    // Craft several at once (the "x5" and "Max" buttons)
    function craft(recipe, times = 1) {
      times = Math.floor(times);
      if (recipe.variable || times < 1 || maxCraftable(recipe) < times) return;
      pushUndo(null);
      for (const [item, amt] of Object.entries(recipe.ingredients)) inventory[item] -= amt * times;
      inventory[recipe.name] = (inventory[recipe.name] || 0) + recipe.amount * times;
      renderInventory();
      renderCrafting();
    }

    // Slime armor: 1 Slime Core + any amount of Slime Gel (at least the minimum). More gel = stronger armor, no cap.
    function canCraftVariable(recipe, gel) {
      gel = Math.floor(gel);
      return gel >= recipe.variable.min && (inventory[recipe.variable.item] || 0) >= gel
        && Object.entries(recipe.ingredients).every(([item, amt]) => (inventory[item] || 0) >= amt);
    }
    function craftVariable(recipe, gel) {
      gel = Math.floor(gel);
      if (!canCraftVariable(recipe, gel)) return;
      pushUndo(null);
      for (const [item, amt] of Object.entries(recipe.ingredients)) inventory[item] -= amt;
      inventory[recipe.variable.item] -= gel;
      const name = makeSlimeArmor(recipe.name, gel);
      inventory[name] = (inventory[name] || 0) + 1;
      renderInventory();
      renderCrafting();
    }

    function renderCrafting() {
      const itemsDiv = document.getElementById('CraftItems');
      const recipesDiv = document.getElementById('CraftRecipes');
      const names = Object.keys(inventory).filter(n => inventory[n] > 0);

      // forget selections for items that are used up
      [...selectedResources].forEach(n => { if (!names.includes(n)) selectedResources.delete(n); });

      itemsDiv.innerHTML = '';
      if (names.length === 0) itemsDiv.textContent = 'Your inventory is empty.';
      names.forEach(n => {
        const el = document.createElement('div');
        el.className = 'CraftItem' + (selectedResources.has(n) ? ' selected' : '');
        el.innerHTML = `<b>${n}</b><span>x${inventory[n]}</span>`;
        el.addEventListener('click', () => {
          if (selectedResources.has(n)) selectedResources.delete(n);
          else selectedResources.add(n);
          renderCrafting();
        });
        itemsDiv.appendChild(el);
      });

      recipesDiv.innerHTML = '';
      if (selectedResources.size === 0) {
        recipesDiv.textContent = 'Select resources to see what you can make.';
        return;
      }

      // every recipe that only needs the selected resources (a variable recipe also needs its gel selected)
      const needed = r => [...Object.keys(r.ingredients), ...(r.variable ? [r.variable.item] : [])];
      const matches = recipes.filter(r => needed(r).every(i => selectedResources.has(i)));
      if (matches.length === 0) {
        recipesDiv.textContent = 'No recipes use only those resources.';
        return;
      }

      matches.forEach(r => {
        const row = document.createElement('div');
        row.className = 'CraftRecipe';
        const needs = Object.entries(r.ingredients)
          .map(([item, amt]) => `${amt} ${item} (have ${inventory[item] || 0})`)
          .join(', ');
        const btns = document.createElement('div');
        btns.style.display = 'flex';
        btns.style.gap = '6px';
        if (r.variable) {
          // slime armor: choose how much gel goes in
          const v = r.variable;
          const have = inventory[v.item] || 0;
          row.innerHTML = `<span><b>${r.name}</b> &mdash; needs ${needs} + ${v.item} (at least ${v.min}, you have ${have}). The more ${v.item} you put in, the stronger it gets, with no limit.</span>`;
          const input = document.createElement('input');
          input.type = 'number';
          input.min = v.min;
          input.value = Math.max(v.min, have);
          input.style.width = '80px';
          const btn = document.createElement('button');
          const refresh = () => { btn.textContent = `Craft with ${Math.floor(input.value) || 0} gel`; btn.disabled = !canCraftVariable(r, input.value); };
          input.addEventListener('input', refresh);
          btn.addEventListener('click', () => craftVariable(r, input.value));
          refresh();
          btns.appendChild(input);
          btns.appendChild(btn);
        } else {
          row.innerHTML = `<span><b>${r.name}</b> x${r.amount} &mdash; needs ${needs}</span>`;
          const maxN = maxCraftable(r);
          const add = (label, times) => {
            const b = document.createElement('button');
            b.textContent = label;
            b.disabled = maxN < times;
            b.addEventListener('click', () => craft(r, times));
            btns.appendChild(b);
          };
          add('Craft', 1);
          add('x5', 5);
          add(`Max (${maxN})`, maxN);
        }
        row.appendChild(btns);
        recipesDiv.appendChild(row);
      });
    }

    function setMenu(name) {
      openMenu = name;
      document.getElementById('InventoryDim').style.display = name ? 'block' : 'none';
      document.getElementById('InventoryPanel').style.display = name === 'inventory' ? 'block' : 'none';
      document.getElementById('CraftingPanel').style.display = name === 'crafting' ? 'block' : 'none';
      document.getElementById('FurnacePanel').style.display = name === 'furnace' ? 'block' : 'none';
      document.getElementById('SpellsPanel').style.display = name === 'spells' ? 'block' : 'none';
      document.getElementById('EnchantPanel').style.display = name === 'enchant' ? 'block' : 'none';
      document.getElementById('ArcanePanel').style.display = name === 'arcane' ? 'block' : 'none';
      document.getElementById('MenuPanel').style.display = name === 'pause' ? 'block' : 'none';
      if (name === 'inventory') renderInventory(); // refresh buttons for the current stamina
      if (name === 'crafting') renderCrafting();
      if (name === 'furnace') renderMachine();
      if (name === 'spells') renderSpells();
      if (name === 'enchant') renderEnchant();
      if (name === 'arcane') renderArcane();
      if (name === 'pause') renderMenu();
    }

    document.getElementById('EndTurnBtn').addEventListener('click', function() {
      endTurn();
      this.blur(); // so Space/Enter don't re-trigger the button
    });
    document.getElementById('UndoBtn').addEventListener('click', function() {
      undo();
      this.blur();
    });
    document.getElementById('InventoryBtn').addEventListener('click', function() {
      setMenu('inventory');
      this.blur();
    });
    document.getElementById('CraftingBtn').addEventListener('click', function() {
      setMenu('crafting');
    });
    document.getElementById('InventoryClose').addEventListener('click', () => setMenu(null));
    document.getElementById('CraftingClose').addEventListener('click', () => setMenu('inventory'));
    document.getElementById('InventoryDim').addEventListener('click', () => setMenu(null));
    document.getElementById('FurnaceClose').addEventListener('click', () => setMenu(null));
    document.getElementById('SpellsClose').addEventListener('click', () => setMenu(null));
    document.getElementById('EnchantClose').addEventListener('click', () => setMenu(null));
    document.getElementById('ArcaneClose').addEventListener('click', () => setMenu(null));
    document.getElementById('MenuClose').addEventListener('click', () => setMenu(null));
    document.getElementById('MenuBtn').addEventListener('click', function() {
      setMenu('pause');
      this.blur();
    });
    document.getElementById('CancelBtn').addEventListener('click', function() {
      cancelAction();
      this.blur();
    });
    document.getElementById('SpellsBtn').addEventListener('click', function() {
      setMenu('spells');
      this.blur();
    });

    document.addEventListener('keydown', e => {
      if (screenMode !== 'playing') return; // title or game over screen is up
      // While a menu is open, only allow closing it
      if (openMenu) {
        if (e.key === 'Escape' ||
            (e.key === 'i' && openMenu === 'inventory') ||
            (e.key === 'c' && openMenu === 'crafting') ||
            (e.key === 'm' && openMenu === 'spells')) setMenu(null);
        return;
      }
      if (e.key === 'i') { setMenu('inventory'); return; }
      if (e.key === 'c') { setMenu('crafting'); return; }
      if (e.key === 'm' && spellsUnlocked()) { setMenu('spells'); return; }

      if (e.key === 'Escape') { // cancel placing / aiming, or else open the menu
        if (placing || casting) cancelAction(); else setMenu('pause');
        return;
      }

      const step = 50;

      if (e.key === 'w') cameraOffsetY -= step;
      if (e.key === 's') cameraOffsetY += step;
      if (e.key === 'a') cameraOffsetX -= step;
      if (e.key === 'd') cameraOffsetX += step;

      if (e.key === ' ') {
        cameraOffsetX = 0;
        cameraOffsetY = 0;
      }

      // End turn: refresh stamina to full
      if (e.key === 'Enter') {
        endTurn();
      }

      generateVisibleMap();
    });

    document.addEventListener('click', function(event) {
      // Clicks on buttons or the inventory shouldn't move the player
      if (screenMode !== 'playing' || openMenu || event.target.closest('button, #InventoryDim, #InventoryPanel, #CraftingPanel, #FurnacePanel, #SpellsPanel, #EnchantPanel, #ArcanePanel, #MenuPanel, #EndScreen')) return;

      const cameraX = PlayerX + cameraOffsetX;
      const cameraY = PlayerY + cameraOffsetY;

      const worldClickX = event.clientX - canvas.width / 2 + cameraX;
      const worldClickY = event.clientY - canvas.height / 2 + cameraY;

      tiles.forEach(tile => {
        if (worldClickX >= tile.x && worldClickX <= tile.x + tileSize &&
            worldClickY >= tile.y && worldClickY <= tile.y + tileSize) {

          if (placing) { // placing mode: only place, don't move/mine/attack
            if (canPlace(tile)) placeBuilding(tile);
            return;
          }

          if (casting) { // aiming a spell: only cast, don't move/mine/attack
            if (canCastAt(tile)) castAt(tile);
            return;
          }

          if (tile.type === 'enchanter' && isAdjacentToPlayer(tile)) { // use the enchanting table
            openEnchanter(tile);
            return;
          }

          if (isMachine(tile) && isAdjacentToPlayer(tile)) { // use the furnace / pressurizer
            openMachine(tile);
            return;
          }

          if (tile.type === 'arcanetable' && isAdjacentToPlayer(tile)) { // use the arcane table
            openArcane(tile);
            return;
          }

          const key = getTileKey(tile.x / tileSize, tile.y / tileSize);
          if (tile.CanMoveTo && !tile.Enemy && reachable.has(key)) {
            pushUndo(null);
            stamina -= reachable.get(key); // 1 stamina per tile traveled
            PlayerX = tile.x;
            PlayerY = tile.y;
            generateVisibleMap();
          } else if (canMine(tile)) {
            mineTile(tile);
          } else if (canAttack(tile)) {
            attackMob(tile);
          }
        }
      });
    });

    function draw() {
      document.getElementById('CancelBtn').style.display = (placing || casting) ? 'block' : 'none';
      const cameraX = PlayerX + cameraOffsetX;
      const cameraY = PlayerY + cameraOffsetY;

      Player.style.left = canvas.width / 2 - cameraOffsetX + 5 + 'px';
      Player.style.top = canvas.height / 2 - cameraOffsetY + 5 + 'px';

      ctx.clearRect(0, 0, canvas.width, canvas.height);
      ctx.strokeStyle = 'black';

      tiles.forEach(tile => {
        const key = getTileKey(tile.x / tileSize, tile.y / tileSize);

        if (tile.type === "forest") ctx.fillStyle = "darkgreen";
        else if (tile.type === "rock") ctx.fillStyle = "#777";
        else if (tile.type === "crate") ctx.fillStyle = "#b5832f";
        else if (tile.type === "furnace") ctx.fillStyle = "#555";
        else if (tile.type === "enchanter") ctx.fillStyle = "#4b2e83";
        else if (tile.type === "arcanetable") ctx.fillStyle = "#1f3a6b";
        else if (tile.type === "pressurizer") ctx.fillStyle = "#3d4f5c";
        else if (reachable.has(key)) ctx.fillStyle = "rgba(255,0,0,0.3)";
        else ctx.fillStyle = "rgba(101,67,33,0.4)";

        const screenX = tile.x - cameraX + canvas.width / 2;
        const screenY = tile.y - cameraY + canvas.height / 2;
        ctx.fillRect(screenX, screenY, tileSize, tileSize);
        ctx.strokeRect(screenX, screenY, tileSize, tileSize);

        // Orange outline on adjacent tiles you can mine right now
        if (canMine(tile)) {
          ctx.strokeStyle = 'orange';
          ctx.lineWidth = 3;
          ctx.strokeRect(screenX + 1.5, screenY + 1.5, tileSize - 3, tileSize - 3);
          ctx.strokeStyle = 'black';
          ctx.lineWidth = 1;
        }

        if (tile.type === 'forest' && tile.hp !== undefined && tile.maxHp) { // a tree a Boar is chopping down
          ctx.fillStyle = 'red';
          ctx.fillRect(screenX + 5, screenY + 3, tileSize - 10, 4);
          ctx.fillStyle = 'lime';
          ctx.fillRect(screenX + 5, screenY + 3, (tileSize - 10) * Math.max(0, tile.hp) / tile.maxHp, 4);
        }

        // Buildings: crates get a boxed X, furnaces a glowing door; both show HP once damaged
        if (isBuilding(tile)) {
          if (tile.type === 'crate') {
            ctx.strokeStyle = '#5a3d12';
            ctx.lineWidth = 3;
            ctx.strokeRect(screenX + 6, screenY + 6, tileSize - 12, tileSize - 12);
            ctx.beginPath();
            ctx.moveTo(screenX + 6, screenY + 6);
            ctx.lineTo(screenX + tileSize - 6, screenY + tileSize - 6);
            ctx.moveTo(screenX + tileSize - 6, screenY + 6);
            ctx.lineTo(screenX + 6, screenY + tileSize - 6);
            ctx.stroke();
            ctx.strokeStyle = 'black';
            ctx.lineWidth = 1;
          } else if (tile.type === 'enchanter') {
            ctx.fillStyle = '#c58cff';
            ctx.beginPath();
            ctx.arc(screenX + tileSize / 2, screenY + tileSize / 2 + 2, 10, 0, Math.PI * 2);
            ctx.fill();
          } else if (tile.type === 'arcanetable') {
            ctx.strokeStyle = '#7ab8ff';
            ctx.lineWidth = 3;
            ctx.beginPath();
            ctx.arc(screenX + tileSize / 2, screenY + tileSize / 2 + 2, 13, 0, Math.PI * 2);
            ctx.stroke();
            ctx.fillStyle = '#7ab8ff';
            ctx.fillRect(screenX + tileSize / 2 - 3, screenY + tileSize / 2 - 1, 6, 6);
            ctx.strokeStyle = 'black';
            ctx.lineWidth = 1;
          } else if (tile.type === 'pressurizer') {
            ctx.fillStyle = mapTotal(tile.queue) > 0 ? '#ff8a1f' : '#1c1c1c';
            ctx.fillRect(screenX + 10, screenY + 14, tileSize - 20, 8);   // the press
            ctx.fillStyle = '#9fd8ff';
            ctx.beginPath();                                              // a diamond shape
            ctx.moveTo(screenX + tileSize / 2, screenY + 26);
            ctx.lineTo(screenX + tileSize / 2 + 8, screenY + 33);
            ctx.lineTo(screenX + tileSize / 2, screenY + 41);
            ctx.lineTo(screenX + tileSize / 2 - 8, screenY + 33);
            ctx.closePath();
            ctx.fill();
            if (mapTotal(tile.ready) > 0) {
              ctx.fillStyle = 'lime';
              ctx.fillRect(screenX + tileSize - 14, screenY + 8, 8, 8);
            }
          } else {
            ctx.fillStyle = mapTotal(tile.queue) > 0 ? '#ff8a1f' : '#1c1c1c';
            ctx.fillRect(screenX + 12, screenY + 22, tileSize - 24, 16);
            if (mapTotal(tile.ready) > 0) {
              ctx.fillStyle = 'lime';
              ctx.fillRect(screenX + tileSize - 14, screenY + 8, 8, 8);
            }
          }
          if (tile.hp < tile.maxHp) {
            ctx.fillStyle = 'red';
            ctx.fillRect(screenX + 5, screenY + 3, tileSize - 10, 5);
            ctx.fillStyle = 'lime';
            ctx.fillRect(screenX + 5, screenY + 3, (tileSize - 10) * tile.hp / tile.maxHp, 5);
          }
        }

        // Blue outline on tiles where you can place the item you're holding
        if (placing && canPlace(tile)) {
          ctx.strokeStyle = 'deepskyblue';
          ctx.lineWidth = 3;
          ctx.strokeRect(screenX + 1.5, screenY + 1.5, tileSize - 3, tileSize - 3);
          ctx.strokeStyle = 'black';
          ctx.lineWidth = 1;
        }

        // Purple outline on enemies you can hit with the spell you're aiming
        if (casting && canCastAt(tile)) {
          ctx.strokeStyle = '#c58cff';
          ctx.lineWidth = 3;
          ctx.strokeRect(screenX + 1.5, screenY + 1.5, tileSize - 3, tileSize - 3);
          ctx.strokeStyle = 'black';
          ctx.lineWidth = 1;
        }

        // Red outline on adjacent mobs you can attack right now
        if (canAttack(tile)) {
          ctx.strokeStyle = 'red';
          ctx.lineWidth = 3;
          ctx.strokeRect(screenX + 1.5, screenY + 1.5, tileSize - 3, tileSize - 3);
          ctx.strokeStyle = 'black';
          ctx.lineWidth = 1;
        }
      });

      drawMobs(cameraX, cameraY);

      // Day/night: fade a dark blue overlay in and out
      displayDarkness += (darknessByHour[hour] - displayDarkness) * 0.05;
      if (displayDarkness > 0.01) {
        ctx.fillStyle = `rgba(5, 10, 40, ${displayDarkness})`;
        ctx.fillRect(0, 0, canvas.width, canvas.height);
      }

      // HUD
      ctx.fillStyle = 'rgba(0, 0, 0, 0.55)';
      ctx.fillRect(10, 8, 350, 84);
      ctx.fillStyle = 'white';
      ctx.font = '20px sans-serif';
      ctx.fillText(`Stamina: ${stamina} / ${maxStamina}`, 20, 34);
      ctx.fillText(`HP: ${hp} / ${maxHP}`, 150, 34);
      ctx.fillText(timeLabel(), 20, 60);
      ctx.font = '14px sans-serif';
      ctx.fillText('World seed: ' + worldSeed, 20, 80);

      let hudY = 98;
      if (maxMana() > 0) {
        ctx.fillStyle = 'rgba(0, 0, 0, 0.55)';
        ctx.fillRect(10, hudY, 350, 26);
        ctx.fillStyle = '#7ab8ff';
        ctx.font = '15px sans-serif';
        ctx.fillText(`Mana: ${mana} / ${maxMana()}`, 20, hudY + 18);
        hudY += 30;
      }
      effects.forEach(e => {
        const def = effectTypes[e.type];
        ctx.fillStyle = 'rgba(0, 0, 0, 0.55)';
        ctx.fillRect(10, hudY, 350, 26);
        ctx.fillStyle = def.color;
        ctx.font = '15px sans-serif';
        ctx.fillText(`${def.name} Lv${e.level} - ${e.turns} turn${e.turns === 1 ? '' : 's'} left`, 20, hudY + 18);
        hudY += 30;
      });

      if (casting) {
        ctx.fillStyle = 'rgba(0, 0, 0, 0.55)';
        ctx.fillRect(10, hudY, 350, 26);
        ctx.fillStyle = '#c58cff';
        ctx.font = '15px sans-serif';
        ctx.fillText(`Casting ${spells[casting].name}  (Esc or Cancel)`, 20, hudY + 18);
        hudY += 30;
      }

      if (placing) {
        ctx.fillStyle = 'rgba(0, 0, 0, 0.55)';
        ctx.fillRect(10, hudY, 350, 26);
        ctx.fillStyle = 'white';
        ctx.font = '15px sans-serif';
        ctx.fillText(`Placing ${placing}  (Esc or Cancel)`, 20, hudY + 18);
      }

      // boss health bars (top centre). The Slime King's damage keeps climbing: that is the race against time.
      let bossY = 70;
      mobs.filter(m => mobTypes[m.type].boss).forEach(m => {
        const w = Math.min(440, canvas.width - 40), x0 = canvas.width / 2 - w / 2;
        ctx.fillStyle = 'rgba(0, 0, 0, 0.65)';
        ctx.fillRect(x0, bossY, w, 32);
        ctx.fillStyle = '#7a1f1f';
        ctx.fillRect(x0 + 4, bossY + 4, w - 8, 12);
        ctx.fillStyle = '#e03a3a';
        ctx.fillRect(x0 + 4, bossY + 4, (w - 8) * Math.max(0, m.hp) / m.maxHp, 12);
        ctx.fillStyle = 'white';
        ctx.font = '13px sans-serif';
        ctx.fillText(`${mobTypes[m.type].name}   HP ${m.hp} / ${m.maxHp}   damage ${m.damage}`, x0 + 6, bossY + 28);
        bossY += 38;
      });

      if (Date.now() < messageUntil) {
        ctx.font = '20px sans-serif';
        const w = ctx.measureText(message).width + 30;
        ctx.fillStyle = 'rgba(0, 0, 0, 0.7)';
        ctx.fillRect(canvas.width / 2 - w / 2, 20, w, 40);
        ctx.fillStyle = 'white';
        ctx.fillText(message, canvas.width / 2 - w / 2 + 15, 47);
      }
      drawRadar();
      requestAnimationFrame(draw);
    }
    // --- Saving and loading ---
    // The game saves to the browser's localStorage after every turn. Terrain is generated from worldSeed, so only
    // the tiles that differ from the generated world (mined, built on) are stored, plus mobs, items and player state.
    const SAVE_KEY = 'tiles_alpha_save_v1';

    function collectSave() {
      const changedTiles = [];
      worldTiles.forEach(t => {
        const gx = t.x / tileSize, gy = t.y / tileSize;
        if (t.type !== t.baseType || t.hp !== undefined || t.rolls) {
          changedTiles.push({ gx, gy, type: t.type, hp: t.hp, maxHp: t.maxHp, pathValue: t.pathValue, queue: t.queue, ready: t.ready, rolls: t.rolls });
        }
      });
      return {
        	defeatedBosses,
        version: 1, savedAt: Date.now(),
        worldSeed, day, hour, PlayerX, PlayerY, hp, stamina, mana, healcd,
        minedThisTurn, shotsThisTurn, killCount, lastHitBy, slimeKills, otherKills, wingUsed,
        effects, inventory, equipped, spellLevels, enchantRolls,
        // enchanted items are made on the fly, so save how to rebuild them
        enchantedItems: Object.values(itemData).filter(d => d.baseName).map(d => ({ base: d.baseName, enchants: d.enchants })),
        generatedItems: Object.values(itemData).filter(d => d.gen).map(d => d.gen), // slime armor is made on the fly too
        tiles: changedTiles,
        mobs,
      };
    }

    function readSave() {
      try {
        const raw = localStorage.getItem(SAVE_KEY);
        if (!raw) return null;
        const data = JSON.parse(raw);
        return data && data.version === 1 ? data : null;
      } catch (e) {
        return null; // no storage, or a broken save
      }
    }

    // Silent on success (it runs every turn). If the browser won't let us save, warn once.
    function saveGame() {
      try {
        localStorage.setItem(SAVE_KEY, JSON.stringify(collectSave()));
        saveWarned = false;
        return true;
      } catch (e) {
        if (!saveWarned) {
          saveWarned = true;
          showMessage("Couldn't autosave: Ur browser sucks.");
        }
        return false;
      }
    }

    // Back to a blank run (does not touch worldSeed)
    function resetState() {
      clearMobs();
      defeatedBosses = {};
      PlayerX = 100; PlayerY = 100;
      cameraOffsetX = 0; cameraOffsetY = 0;
      inventory = {};
      equipped = { tool: null, weapon: null, head: null, body: null, feet: null, back: null };
      mana = 0; casting = null; minedThisTurn = false; shotsThisTurn = 0;
      spellLevels = { manaBolt: 1, mend: 1, cleanse: 1 };
      enchantRolls = {};
      activeEnchanter = null; activeArcane = null; activeMachine = null;
      day = 1; hour = 8; healcd = 0;
      placing = null; selectedItem = null; undoStack = [];
      selectedResources.clear();
      effects = [];
      killCount = 0; lastHitBy = [];
      slimeKills = 0; otherKills = 0; wingUsed = false;
      maxStamina = baseMaxStamina; maxHP = baseMaxHP;
      stamina = maxStamina; hp = maxHP;
      worldTiles.clear();
      displayDarkness = darknessByHour[hour];
    }

    function newGame() {
      resetState();
      worldSeed = Math.floor(Math.random() * 1e9); // a brand new world
      ensureSpawnTile();
      hideEndScreen();
      renderInventory();
      generateVisibleMap();
      showMessage('New game. Good luck!');
    }

    function loadGame() {
      const data = readSave();
      if (!data) { showMessage('No save found'); return false; }
      resetState();
      worldSeed = data.worldSeed; // terrain depends on it, so restore it before any tile is made
      (data.enchantedItems || []).forEach(e => { if (itemData[e.base]) makeEnchanted(e.base, e.enchants); });
      (data.generatedItems || []).forEach(g => { if (g.kind === 'slime' && slimeArmor[g.base]) makeSlimeArmor(g.base, g.gel); });
      (data.tiles || []).forEach(t => {
        const tile = getOrCreateTile(t.gx, t.gy);
        tile.type = t.type;
        tile.CanMoveTo = t.type === 'plain';
        ['hp', 'maxHp', 'pathValue', 'queue', 'ready', 'rolls'].forEach(k => { if (t[k] !== undefined) tile[k] = t[k]; });
      });
      defeatedBosses = data.defeatedBosses || {};
      day = data.day; hour = data.hour;
      PlayerX = data.PlayerX; PlayerY = data.PlayerY;
      hp = data.hp; stamina = data.stamina; mana = data.mana; healcd = data.healcd || 0;
      minedThisTurn = !!data.minedThisTurn; shotsThisTurn = data.shotsThisTurn || 0;
      killCount = data.killCount || 0; lastHitBy = data.lastHitBy || [];
      slimeKills = data.slimeKills || 0; otherKills = data.otherKills || 0; wingUsed = !!data.wingUsed;
      effects = data.effects || [];
      inventory = data.inventory || {};
      equipped = Object.assign({ tool: null, weapon: null, head: null, body: null, feet: null, back: null }, data.equipped);
      spellLevels = data.spellLevels || { manaBolt: 1, mend: 1, cleanse: 1 };
      enchantRolls = data.enchantRolls || {};
      setMobs(data.mobs || []);
      ensureSpawnTile();
      displayDarkness = darknessByHour[hour];
      hideEndScreen();
      renderInventory();
      generateVisibleMap();
      showMessage(`Loaded: day ${day}, ${String(hour).padStart(2, '0')}:00`);
      return true;
    }

    // --- Title and game over screens ---
    function saveLabel(save) {
      return `Day ${save.day}, ${String(save.hour).padStart(2, '0')}:00 (saved ${new Date(save.savedAt).toLocaleString()})`;
    }

    function hideEndScreen() {
      screenMode = 'playing';
      document.getElementById('EndScreen').style.display = 'none';
    }

    function showEndScreen(kind) { // kind: 'title' or 'gameover'
      screenMode = kind;
      setMenu(null);
      placing = null;
      casting = null;
      const save = readSave();
      const buttons = document.getElementById('EndButtons');
      buttons.innerHTML = '';
      const addButton = (label, fn, disabled) => {
        const b = document.createElement('button');
        b.textContent = label;
        b.disabled = !!disabled;
        b.onclick = fn;
        buttons.appendChild(b);
      };
      const stats = `Day reached: <b>${day}</b><br>Enemies defeated: <b>${killCount}</b>`;
      const title = document.getElementById('EndTitle');
      const text = document.getElementById('EndText');
      const box = document.getElementById('EndStats');
      if (kind === 'title') {
        title.textContent = 'Tiles';
        text.textContent = 'Saves and stuff idk, its like the thingy.';
        box.innerHTML = save ? `Saved game: <b>${saveLabel(save)}</b>` : 'No saved game yet.';
        addButton(save ? 'Continue' : 'Continue (no save)', loadGame, !save);
        addButton('New game', newGame);
      } else if (kind === 'gameover') {
        title.textContent = 'You died. Skill issue.';
        text.textContent = 'The night got you. Your save has been deleted. Get better next time.';
        box.innerHTML = stats + `<br>Killed by: <b>${lastHitBy.length ? lastHitBy.map(t => (mobTypes[t] && mobTypes[t].name) || t).join(', ') : 'unknown'}</b>`;
        addButton('New game', newGame);
      }
      document.getElementById('EndScreen').style.display = 'flex';
    }

    // --- Menu (Menu button or Esc): just a New game button ---
    function renderMenu() {
      const box = document.getElementById('MenuContent');
      box.innerHTML = '';
      const b = document.createElement('button');
      b.textContent = 'New game';
      b.onclick = () => {
        // the game autosaves every turn, so starting over replaces your save: ask first
        if (confirm('Start a new game? Your current game will be lost.')) newGame();
      };
      box.appendChild(b);
    }

    function spawnTymcio() {
      const area = spawnArea("Tymcio");
      const pgx = PlayerX / tileSize, pgy = PlayerY / tileSize;
      for (let attempt = 0; attempt < 50; attempt++) {
        const gx = pgx + Math.floor(Math.random() * 11) - 5;
        const gy = pgy + Math.floor(Math.random() * 11) - 5;
        if (Math.max(Math.abs(gx - pgx), Math.abs(gy - pgy)) < 3) continue;
        const tile = getOrCreateTile(gx, gy);
        if (!tile.CanMoveTo || tile.Enemy || !area.has(getTileKey(gx, gy))) continue;
        addMob("Tymcio", gx, gy);
        return;
      }
    }

    
        setCanvas();

    Player.style.left = canvas.width / 2 - cameraOffsetX + 5 + 'px';
    Player.style.top  = canvas.height / 2 - cameraOffsetY + 5 + 'px';

    // Never spawn inside a tree: the starting tile is always plain
    ensureSpawnTile();
    // Removed: the debug Tymcio that spawned near the start (it could land on top of the player
    // or inside a tree). Tymcio can still appear via the rare rock-mining roll.
    // To test him, run spawnTymcio() from the browser console.
    generateVisibleMap();
    showEndScreen('title'); // start on the title screen: Continue or New game
     // the Slime King is always present, but he starts far away and doesn't move until you get close
    requestAnimationFrame(draw);
    
  </script>
</body>
</html>
