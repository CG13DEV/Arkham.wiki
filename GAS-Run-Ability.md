# 🔗 Полная цепочка: Ability → MaxWalkSpeed

## Пошаговое выполнение:

```
┌─────────────────────────────────────────────────────────────────┐
│ 1. НАЖАТА КЛАВИША SHIFT                                         │
└─────────────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────────────┐
│ ArkhamCharacter.cpp:136                                         │
│ void AArkhamCharacter::Input_RunPressed()                       │
│ {                                                               │
│     StartRun(); // Вызов метода базового класса AHuman         │
│ }                                                               │
└─────────────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────────────┐
│ Human.cpp:218                                                   │
│ void AHuman::StartRun()                                         │
│ {                                                               │
│     // Поиск способности с тегом "Ability.Movement.Run"        │
│     for (const FGameplayAbilitySpec& Spec : ...)               │
│     {                                                           │
│         if (Spec.Ability->AbilityTags.HasTag(Tag_Ability_Run)) │
│         {                                                       │
│             AbilitySystem->TryActivateAbility(Spec.Handle);    │
│         }                                                       │
│     }                                                           │
│ }                                                               │
└─────────────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────────────┐
│ GA_HumanRun.cpp:21                                              │
│ void UGA_HumanRun::ActivateAbility(...)                        │
│ {                                                               │
│     // Создаём GameplayEffect программно                       │
│     UGameplayEffect* RunEffect = NewObject<UGameplayEffect>(); │
│     RunEffect->DurationPolicy = Infinite;                      │
│                                                                 │
│     // КЛЮЧЕВОЙ МОМЕНТ: Настраиваем модификатор               │
│     FGameplayModifierInfo ModInfo;                             │
│     ModInfo.Attribute = UHumanAttributeSet::GetMoveSpeedAttribute(); │
│     ModInfo.ModifierOp = EGameplayModOp::Override;             │
│     ModInfo.ModifierMagnitude = FScalableFloat(450.0f);        │
│     RunEffect->Modifiers.Add(ModInfo);                         │
│                                                                 │
│     // Применяем эффект к владельцу                            │
│     ActorInfo->AbilitySystemComponent->ApplyGameplayEffectSpecToSelf(*Spec); │
│ }                                                               │
└─────────────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────────────┐
│ ВНУТРИ ABILITY SYSTEM COMPONENT (Engine Code)                   │
│ - GameplayEffect применяется                                    │
│ - Атрибут MoveSpeed в HumanAttributeSet ИЗМЕНЯЕТСЯ: 200 → 450  │
│ - Триггерится делегат OnAttributeValueChange                    │
└─────────────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────────────┐
│ Human.cpp:146-147 (BindASCDelegates)                           │
│ AbilitySystem->GetGameplayAttributeValueChangeDelegate(        │
│     UHumanAttributeSet::GetMoveSpeedAttribute())               │
│     .AddUObject(this, &AHuman::OnMoveSpeedChanged);            │
│                                                                 │
│ ↓ ДЕЛЕГАТ ВЫЗЫВАЕТСЯ АВТОМАТИЧЕСКИ ↓                          │
└─────────────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────────────┐
│ Human.cpp:153-157                                               │
│ void AHuman::OnMoveSpeedChanged(const FOnAttributeChangeData& Data) │
│ {                                                               │
│     // ТУТ ПРОИСХОДИТ МАГИЯ! 🎯                                │
│     GetCharacterMovement()->MaxWalkSpeed = Data.NewValue;      │
│     //                          ↑                               │
│     //                  Data.NewValue = 450.0f                 │
│ }                                                               │
└─────────────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────────────┐
│ РЕЗУЛЬТАТ: CharacterMovement->MaxWalkSpeed = 450               │
│ Персонаж бежит со скоростью 450!                               │
└─────────────────────────────────────────────────────────────────┘
```

---

## 📍 Ключевые места в коде:

### ✅ **1. Создание модификатора (GA_HumanRun.cpp:73-76)**
```cpp
FGameplayModifierInfo ModInfo;
ModInfo.Attribute = UHumanAttributeSet::GetMoveSpeedAttribute(); // ← Какой атрибут
ModInfo.ModifierOp = EGameplayModOp::Override;                    // ← Как изменить (перезаписать)
ModInfo.ModifierMagnitude = FScalableFloat(RunSpeed);             // ← Новое значение (450)
```

### ✅ **2. Подписка на изменения (Human.cpp:146-147)**
```cpp
AbilitySystem->GetGameplayAttributeValueChangeDelegate(UHumanAttributeSet::GetMoveSpeedAttribute())
    .AddUObject(this, &AHuman::OnMoveSpeedChanged);
```
Это означает: **"Когда атрибут MoveSpeed изменится, вызови метод OnMoveSpeedChanged"**

### ✅ **3. Применение к движению (Human.cpp:155)**
```cpp
void AHuman::OnMoveSpeedChanged(const FOnAttributeChangeData& Data)
{
    GetCharacterMovement()->MaxWalkSpeed = Data.NewValue; // ← ВОТ ОНО!
}
```

---

## 🎯 Почему это работает через делегаты?

### Без делегатов (❌ плохо):
```cpp
// Пришлось бы в каждом фрейме проверять
void Tick()
{
    float CurrentMoveSpeed = Attributes->GetMoveSpeed();
    if (LastMoveSpeed != CurrentMoveSpeed)
    {
        GetCharacterMovement()->MaxWalkSpeed = CurrentMoveSpeed;
        LastMoveSpeed = CurrentMoveSpeed;
    }
}
```

### С делегатами (✅ хорошо):
```cpp
// Один раз подписываемся
BindASCDelegates() 
{
    ASC->OnAttributeChange.AddUObject(this, &OnMoveSpeedChanged);
}

// И автоматически вызывается ТОЛЬКО когда атрибут изменился
OnMoveSpeedChanged(Data)
{
    MaxWalkSpeed = Data.NewValue;
}
```

---

## 🔄 При отпускании Shift:

```
1. Input_RunReleased() → StopRun()
2. StopRun() → AbilitySystem->CancelAbilities()
3. GA_HumanRun::EndAbility() → RemoveActiveGameplayEffect()
4. GameplayEffect удаляется
5. MoveSpeed возвращается к базовому (200)
6. OnMoveSpeedChanged вызывается снова: 450 → 200
7. MaxWalkSpeed = 200
```

---

## 🎓 Преимущества этого подхода:

✅ **Автоматическая синхронизация**: Любое изменение MoveSpeed (от любого GE) автоматически обновит MaxWalkSpeed  
✅ **Репликация**: Работает в мультиплеере (атрибут реплицируется)  
✅ **Расширяемость**: Можно добавить другие эффекты (замедление, ускорение) без изменения кода  
✅ **Предсказуемость**: GAS управляет всеми модификаторами (стаки, приоритеты)  

---

## 🐛 Почему может не работать:

❌ **Делегат не подписан** → OnMoveSpeedChanged не вызывается  
❌ **Ability не выдана** → GA_HumanRun не в списке DefaultAbilities  
❌ **GameplayEffect не применился** → Проверить логи ActiveRunEffectHandle  
❌ **Атрибут не инициализирован** → MoveSpeed имеет неправильное начальное значение  

---

Теперь запустите проект и проверьте логи - вы увидите всю эту цепочку в реальном времени! 🚀