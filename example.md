# server_scripts
```javascript

const SEShared = ContentPacks.getShared('server','com.whisent.seteffects.SetEffects')
const SetEvents = SEShared.setEvents
const SetApi = SEShared.setApi

//注册事件
SetEvents.registry(event=>{
    event.create(['leather_helmet','leather_chestplate','leather_leggings','leather_boots'],'example:leather_set')
            .addPotionEffect('speed',0,false,false)
    event.create(["iron_helmet",'iron_chestplate','iron_leggings','iron_boots'],'example:iron_set')
            .addAttribute("minecraft:generic.armor",KLUtils.genUUID('iron_set'),2.0,'addition')
            .setCounts(2)
    event.create(["iron_helmet",'iron_chestplate','iron_leggings','iron_boots'],'example:heavy_iron_set')
            .addAttribute("minecraft:generic.armor",KLUtils.genUUID('heavy_iron_set'),4.0,'addition')
            .addAttribute("minecraft:generic.movement_speed",KLUtils.genUUID('heavy_iron_set'),-0.07,'multiply_total')

    
    event.create(['golden_helmet',"golden_chestplate","golden_leggings","golden_boots"],'example:gold_set')
            .addPotionEffect('haste',0,false,false)
            .addPotionEffect('speed',0,false,false)

    event.create(['diamond_helmet',"diamond_chestplate","diamond_leggings","diamond_boots"],'example:diamond_set')
            .addAttribute("minecraft:generic.armor",KLUtils.genUUID('diamond_set'),2.0,'addition')
            .addAttribute("minecraft:generic.armor_toughness",KLUtils.genUUID('diamond_set'),2.0,'addition')

    event.create(['netherite_helmet',"netherite_chestplate","netherite_leggings","netherite_boots"],'example:netherite_set')
            .addPotionEffect('fire_resistance',0,false,false)
            .addPotionEffect('resistance',0,false,false)
            .addAttribute("minecraft:generic.armor_toughness",KLUtils.genUUID('netherite_set'),4.0,'addition')
            .injectFallFunc((event,set)=>{
                event.setDistance(event.getDistance() * 0.5)
            })
    event.create(["shield",'#minecraft:swords'],'example:shield_set')
            .addAttribute("minecraft:generic.knockback_resistance",KLUtils.genUUID('shield'),1.0,'addition')
            .addAttribute("minecraft:generic.armor",KLUtils.genUUID('shield'),1.0,'addition')
})
//可以在注册后用该事件修改套装的属性
SetEvents.modification(event=>{

})

//配置事件便于开发者通过脚本动态地进行配置
SetEvents.config(event=>{
    const {config} = event
    config.setEnableEquipmentRange('all')
    config.setEnableLivingToTriggerSetEffects(false)
    config.setEnableTickLogic(false)
    config.addWhitelist('#forge:armors','armor')
})

```

# client_scripts
```javascript

const SetTooltipEvents = ContentPacks.getShared('client','com.whisent.seteffects.client.SetTooltipEvents')
SetTooltipEvents.modify(event=>{
    event.hideItemTooltip('#minecraft:swords','shift',true)
    event.hideSetTooltip('example:heavy_iron_set','shift',true)
})
SetTooltipEvents.shift('example:leather_set',(event)=>{
    const {item,text,count,advance,set,util} = event
    if (event.count == 4) {
        text.add(2,Text.translatable("tooltip.example.four_pieces").gray())
        util.createPotionEffectTooltip(text,3,'speed',0,null,null,false)
        text.add(4,"")
    }
})
SetTooltipEvents.shift("example:iron_set",event=>{
    const {item,text,count,advance,set,util} = event
    if (event.count >= 2) {
        text.add(2,Text.translatable("tooltip.example.two_pieces").gray())
        util.createAttributeTooltip(text,3,'minecraft:generic.armor',2.0,null,null,false)
    }
    if (event.count == 4) {
        text.add(4,Text.translatable("tooltip.example.four_pieces").gray())
        util.createAttributeTooltip(text,5,'minecraft:generic.armor',4.0,null,Text.of("(额外)"),false)
        util.createAttributeTooltip(text,6,"minecraft:generic.movement_speed",-0.07,null,null,true)
        text.add(7,"")
    }
})
SetTooltipEvents.shift('example:gold_set',(event)=>{
    const {item,text,count,advance,set,util} = event
    if (event.count == 4) {
        text.add(2,Text.translatable("tooltip.example.four_pieces").gray())
        util.createPotionEffectTooltip(text,3,'haste',0,null,null,false)
        util.createPotionEffectTooltip(text,4,'speed',0,null,null,false)
        text.add(5,"")
    }
})
SetTooltipEvents.shift('example:diamond_set',(event)=>{
    const {item,text,count,advance,set,util} = event
    if (event.count == 4) {
        text.add(2,Text.translatable("tooltip.example.four_pieces").gray())
        util.createAttributeTooltip(text,3,'minecraft:generic.armor',2.0,null,null,false)
        util.createAttributeTooltip(text,4,"minecraft:generic.armor_toughness",2.0,null,null,false)
        text.add(5,"")
    }
})
SetTooltipEvents.shift('example:netherite_set',(event)=>{ 
    const {item,text,count,advance,set,util} = event
    if (event.count == 4) {
        text.add(2,Text.translatable("tooltip.example.four_pieces").gray())
        util.createAttributeTooltip(text,3,'minecraft:generic.knockback_resistance',1.0,null,null,false)
        util.createPotionEffectTooltip(text,4,'fire_resistance',0,null,null)
        util.createPotionEffectTooltip(text,5,'resistance',0,null,null)
        text.add(6,Text.of("减轻摔落伤害").darkAqua())
        text.add(7,"")
    }
})

SetTooltipEvents.shift('example:shield_set',(event)=>{
    const {item,text,count,advance,set,util} = event
    if (event.count == 2) {
        text.add(2,Text.translatable("tooltip.example.equipment_set").gray())
        util.createAttributeTooltip(text,3,'minecraft:generic.knockback_resistance',1.0,Color.AQUA,null,false)
        text.add(4,"")
    }
})

```
# assets/kubejs/lang/zh_cn.json
```json
{
    "tag.forge.armors.helmets":"任意头盔",

    "tag.minecraft.swords":"任意剑",

    "set.example.leather_set":"皮革",
    "set.example.iron_set":"铁",
    "set.example.gold_set":"金",
    "set.example.diamond_set":"钻石",
    "set.example.netherite_set":"下界合金",
    "set.example.shield_set":"盾剑",

    "tooltip.example.four_pieces":"四件套:",
    "tooltip.example.two_pieces":"二件套",

    "tooltip.example.equipment_set":"生效时:"
}
```