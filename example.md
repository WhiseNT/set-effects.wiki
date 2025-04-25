>server_scripts
```javascript
//priority:0
//import Shared 导入Shared
/**
 * @type {SetEffects_}
 */
const SetEffects = ContentPacks.getShared('server','com.whisent.seteffects')
//get Updater 获取Updater
const SetEffectsDataUpdater = SetEffects.dataUpdater
/**
 * get SetRangeManager,you can use its methods to change the range of set.
 * @type {SetRangeManager_}
 */
const SetRangeManager = SetEffects.setRangeManager
/**@type {SetEventJS} */
const SetEvents = SetEffects.setEvents
let uuid = UUID.fromString('DCB7B9C9-0040-3F8B-30B0-E06A17236678')

SetEvents.registry(event=>{
    event.create(["minecraft:leather_helmet","minecraft:leather_chestplate",
        "minecraft:leather_leggings","minecraft:leather_boots"],"leather_basic")
        .setName('Basic Leather Set')
        .addPotionEffect('speed',1,false,false)
        .addPotionEffect('jump_boost',0,false,false)
        .addAttribute("minecraft:generic.max_health",uuid,5,'addition')
        .setCounts(2)
    event.create(["minecraft:leather_helmet","minecraft:leather_chestplate",
        "minecraft:leather_leggings","minecraft:leather_boots"],"leather")
        .setName('Leather Set')
        .addAttribute("minecraft:generic.max_health",uuid,10,'addition')
        .addPotionEffect('speed',0,false,false)
        .addAttribute("minecraft:generic.attack_speed",UUID.fromString('38663ac4-26e0-ea8c-f65f-edb9e930c57c'),0.3,'addition')
        .setCounts(4)
        .injectFallFunc((event,set)=>{
            event.setDistance(event.getDistance()-3)
        })

})
/**
 * Setting the set slots' range.
 * CuriosSlots + ArmorSlots + HandSlots
 */
SetRangeManager.all()
//Add these items to Blacklist in "weapon" slots( HandSlots )
SetRangeManager.addBlacklist('minecraft:leather_helmet',"weapon")
SetRangeManager.addBlacklist("minecraft:leather_chestplate","weapon")
SetRangeManager.addBlacklist("minecraft:leather_leggings","weapon")
SetRangeManager.addBlacklist("minecraft:leather_boots","weapon")
/**
 * For the sets had been registered,you can use modification event to edit.
 * getSet method will return a set instance
 * getSets method will return a Array<EffectiveSet>
 * getMaps method will return the SetsMap,which has all infomations of the Sets.
 */
SetEvents.modification(event=>{

})

```
>client_scripts
```javascript
/**@type {SetsTooltipInjectHelper_} */
const TooltipHelper = ContentPacks.getShared('client','com.whisent.seteffects.tooltip')
//hide the "leather_basic" set 's tooltips
TooltipHelper.setFlag('leather_basic',false)
TooltipHelper.injectShiftTooltipFunc('leather',(event,item,advance,text,set,count)=>{
    if (count >= 2){
        text.add(2,"§7Two Pieces:")
        text.add(3,"§9Speed II")
        text.add(4,"§9Jump Boost")
        text.add(5,"§9+5 Max_Health")
    }
    if (count >= 4) {
        text.add(6,"§7Four Pieces:")
        text.add(7,"§4Speed I")
        text.add(8,"§9+5 Max_Health")
        text.add(9,"§9+0.3 Attack_Speed")
        text.add(10,"§3Reduce the fall damage")
    }
})
```