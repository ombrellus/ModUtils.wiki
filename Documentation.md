## Properties
|Type|Description|
|---|---|
|Dictionary|customUpgrades|
|Dictionary[]|customOptions|
|Dictionary[]|customBosses|
|Dictionary[]|customBossQueue|
|Dictionary[]|customEnemies|
|Window|optionPage|
|Node|gameScene|
## Functions
|Type|Description|
|---|---|
|void|addEnemyToPool(modName:String, name:String, _weigth:float)|
|void|resetModEnemies(modName:String)|
|void|addBossToPool(modName:String, name:String, possibility:float = 1.0, amount:int = 1)|
|void|addBossToQueue(modName:String, name:String, pos:int)|
|void|resetModBosses(modName:String)|
|void|resetModBossQueue(modName:String)|
|void|addUpgradesToPool(modName:String, upgrades:Dictionary)|
|void|addDirectUpgradesToPool(upgrades:Dictionary, shop:Window)|
|void|resetModUpgrades(modName:String)|
|void|addCustomCursor(modName:String, name:String, _center:Vector2 = Vector2(100,100)|
|void|addCustomToggleOption(modName:String,optionMenuName:String,page:String, optionInternal:String,startsEnabled:bool=false, extraActivationCallable:Callable=func(val):pass)|
|void|addCustomToggleOptionDirectToMenu(modName:String,optionMenuName:String,page:String, optionInternal:String,startsEnabled:bool=false, extraActivationCallable:Callable=func(val):pass)|
|void|addCustomSliderOption(modName:String,optionMenuName:String,page:String, optionInternal:String,sliderSettings:Vector4= Vector4(0,50,25,1), extraActivationCallable:Callable=func(val):pass)|
|void|addCustomSliderOptionDirectToMenu(modName:String,optionMenuName:String,page:String, optionInternal:String,sliderSettings:Vector4 = Vector4(0,50,25,1), extraActivationCallable:Callable=func(val):pass)|
|void|addCustomChoiceOption(modName:String,optionMenuName:String,page:String, optionInternal:String,choices:Dictionary, defaultChoice:String,extraActivationCallable:Callable=func(val):pass|
|void|addCustomChoiceOptionDirectToMenu(modName:String,optionMenuName:String,page:String, optionInternal:String,choices:Dictionary, defaultChoice:String,extraActivationCallable:Callable=func(val):pass)|