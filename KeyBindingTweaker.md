# English

## Introduction & Features
KeyBinding Tweaker is a CraftTweaker plugin.It allows the user to register new KeyBindings via scripts, and check if a KeyBinding is Pressed.

## Frequently Used Classes
### ConflictContext(Stores IConflictContext)
#### Introduction
(IConflictContext) identifies the usage context of a KeyBinding. Key bindings will not be triggered outside of the specified usage context.
#### Import
```java
import kbtwkr.keybinding.ConflictContext;
```
#### Variables & Functions
```scala
/**
Can be triggered in all contexts;
**/
val UNIVERSAL: IConflictContext

/**
Can be triggered when no gui is opened;
**/
val IN_GAME: IConflictContext

/**
Can be triggered when gui is opened;
**/
val GUI: IConflictContext
```
### Modifier(Stores IModifier)
#### Introduction
(IModifier) identifies the KeyModifier of a KeyBinding.
#### Import
```java
import kbtwkr.keybinding.Modifier;
```
#### Variables & Functions
```scala
val CONTROL: IModifier

val SHIFT: IModifier

val ALT: IModifier

/**
No KeyModifier;
**/
val NONE: IModifier
```
### KeyBinding
#### Introduction
The class of a KeyBinding. Different from Minecraft Vanilla KeyBinding class, this one will be loaded on serverside as well.
#### Import
```java
import kbtwkr.keybinding.KeyBinding;
```
#### Variables & Functions
```scala
/**
Static, constructs an instance of normal KeyBinding,
whose usage WON'T be auto-synced to the server;

descKey is the localization key of the description of the KeyBinding;

categoryKey is the localization key of the description of
the category the KeyBinding in;

keyCode is the integer key code representing the keypress,
you can find the key codes in kbtwkr.keybinding.Keys;
**/
def createNormal(
	descKey: string, ctx: IConflictContext,
	mod: IModifier, keyCode: int, categoryKey: string
): KeyBinding

/**
Static, constructs an instance of server-synchronous KeyBinding,
whose usage WILL be auto-synced to the server;

descKey is the localization key of the description of the KeyBinding;

categoryKey is the localization key of the description of
the category the KeyBinding in;

keyCode is the integer key code representing the keypress,
you can find the key codes in kbtwkr.keybinding.Keys;
**/
def createSyncable(
	descKey: string, ctx: IConflictContext,
	mod: IModifier, keyCode: int, categoryKey: string
): KeyBinding

/**
Whether the usage of the KeyBinding should be synced to the server;
**/
def shouldSync(): bool

/**
Whether the KeyBinding is down(See Vanilla KeyBinding#isKeyDown);
Only valid when called on the clientside, and always returns false when called on the serverside;
The detection of KeyBinding press status on the serverside is described
in "Expansions";
**/
def isKeyDown(): bool

/**
Whether the KeyBinding is pressed(See Vanilla KeyBinding#isPressed);
Only valid when called on the clientside, and always returns false when called on the serverside;
For the difference between this function and isKeyDown, see the notes;
**/
def isPressed(): bool
```
#### Notes
The difference between isKeyDown and isPressed,
see [Diesieben07\'s Explanation](https://forums.minecraftforge.net/topic/88625-reliable-way-to-check-if-a-key-has-been-tapped-once/?do=findComment&comment=413637 "Diesieben07's Explanation")

### KeyBindingRegisterEvent
#### Introduction
The event for registry of KeyBindings.
#### Import
```java
import kbtwkr.event.KeyBindingRegisterEvent;
```
#### Variables & Functions
```scala
/**
Register a KeyBinding;
**/
def addKeyBinding(binding: KeyBinding): void
```
### EventManager
#### Introduction
Management class of KeyBindingTweaker\'s events.
#### Import
```java
import kbtwkr.event.EventManager;
```
#### Variables & Functions
```scala
/**
Static, get the instance of EventManager;
**/
def getInstance(): EventManager

/**
Clear all event listeners;
**/
def clear(): void

/**
Add a listener of KeyBindingRegisterEvent;
**/
def onKeyBindingRegister(event: function<KeyBindingRegisterEvent>): void
```

### Keys
#### Introduction
Reference class of key codes.
#### Import
```java
import kbtwkr.keybinding.Keys;
```
#### Variables & Functions
```scala
val KEY_NONE: int
val KEY_ESCAPE: int
val KEY_1: int
val KEY_2: int
val KEY_3: int
val KEY_4: int
val KEY_5: int
val KEY_6: int
val KEY_7: int
val KEY_8: int
val KEY_9: int
val KEY_0: int
val KEY_MINUS: int
val KEY_EQUALS: int
val KEY_BACK: int
val KEY_TAB: int
val KEY_Q: int
val KEY_W: int
val KEY_E: int
val KEY_R: int
val KEY_T: int
val KEY_Y: int
val KEY_U: int
val KEY_I: int
val KEY_O: int
val KEY_P: int
val KEY_LBRACKET: int
val KEY_RBRACKET: int
val KEY_RETURN: int
val KEY_LCONTROL: int
val KEY_A: int
val KEY_S: int
val KEY_D: int
val KEY_F: int
val KEY_G: int
val KEY_H: int
val KEY_J: int
val KEY_K: int
val KEY_L: int
val KEY_SEMICOLON: int
val KEY_APOSTROPHE: int
val KEY_GRAVE: int
val KEY_LSHIFT: int
val KEY_BACKSLASH: int
val KEY_Z: int
val KEY_X: int
val KEY_C: int
val KEY_V: int
val KEY_B: int
val KEY_N: int
val KEY_M: int
val KEY_COMMA: int
val KEY_PERIOD: int
val KEY_SLASH: int
val KEY_RSHIFT: int
val KEY_MULTIPLY: int
val KEY_LMENU: int
val KEY_LEFT_ALT: int
val KEY_SPACE: int
val KEY_CAPITAL: int
val KEY_F1: int
val KEY_F2: int
val KEY_F3: int
val KEY_F4: int
val KEY_F5: int
val KEY_F6: int
val KEY_F7: int
val KEY_F8: int
val KEY_F9: int
val KEY_F10: int
val KEY_NUMLOCK: int
val KEY_SCROLL: int
val KEY_NUMPAD7: int
val KEY_NUMPAD8: int
val KEY_NUMPAD9: int
val KEY_SUBTRACT: int
val KEY_NUMPAD4: int
val KEY_NUMPAD5: int
val KEY_NUMPAD6: int
val KEY_ADD: int
val KEY_NUMPAD1: int
val KEY_NUMPAD2: int
val KEY_NUMPAD3: int
val KEY_NUMPAD0: int
val KEY_DECIMAL: int
val KEY_F11: int
val KEY_F12: int
val KEY_F13: int
val KEY_F14: int
val KEY_F15: int
val KEY_F16: int
val KEY_F17: int
val KEY_F18: int
val KEY_KANA: int
val KEY_F19: int
val KEY_CONVERT: int
val KEY_NOCONVERT: int
val KEY_YEN = 0x7D: int
val KEY_NUMPADEQUALS: int
val KEY_CIRCUMFLEX: int
val KEY_AT: int
val KEY_COLON: int
val KEY_UNDERLINE: int
val KEY_KANJI: int
val KEY_STOP: int
val KEY_AX: int: int
val KEY_UNLABELED: int
val KEY_NUMPADENTER: int
val KEY_RCONTROL: int
val KEY_SECTION: int
val KEY_NUMPADCOMMA: int
val KEY_DIVIDE: int
val KEY_SYSRQ: int
val KEY_RMENU: int
val KEY_RIGHT_ALT: int
val KEY_FUNCTION: int
val KEY_PAUSE: int
val KEY_HOME: int
val KEY_UP: int
val KEY_PRIOR: int
val KEY_LEFT: int
val KEY_RIGHT: int
val KEY_END: int
val KEY_DOWN: int
val KEY_NEXT: int
val KEY_INSERT: int
val KEY_DELETE: int
val KEY_CLEAR: int
val KEY_LMETA: int
val KEY_LWIN: int
val KEY_RMETA: int
val KEY_RWIN: int
val KEY_APPS: int
val KEY_POWER: int
val KEY_SLEEP: int
```
## Expansions
### IPlayer
#### Variables & Functions
```scala
/**
Get the time that the server synchronous KeyBinding
has been pressed on the serverside;
**/
def getPressedTimeServer(binding: KeyBinding): int

/**
Whether the server synchronous KeyBinding
is pressed on the serverside;
**/
def isKeyDownServer(binding: KeyBinding): bool
```

## Example Script
Register a server synchronous KeyBinding with description name \"test.key\"(locale key)
in the category \"test.category\"(locale key).

The KeyBinding is bound to the X key with Shift key as modifier, can be triggered in all contexts.

In every serverside player tick if the KeyBinding is triggered,
a chat text will be sent to the player
with content\"Key is down on the server for ${The ticks the KeyBinding has been triggered}.\"

In every clientside player tick if the KeyBinding is triggered,
a chat text will be sent to the player
with content"Key is down on the client.\"
```javascript
import kbtwkr.event.EventManager;
import kbtwkr.event.KeyBindingRegisterEvent;
import kbtwkr.keybinding.KeyBinding;
import kbtwkr.keybinding.ConflictContext;
import kbtwkr.keybinding.Modifier;
import kbtwkr.keybinding.Keys;

import crafttweaker.events.IEventManager;
import crafttweaker.event.PlayerTickEvent;
import crafttweaker.player.IPlayer;

val manager as EventManager = EventManager.getInstance();
val testKeyBinding as KeyBinding = KeyBinding.createSyncable("test.key",
	ConflictContext.UNIVERSAL, Modifier.SHIFT, Keys.KEY_X, "test.category");

manager.onKeyBindingRegister(function(event as KeyBindingRegisterEvent) {
	event.addKeyBinding(testKeyBinding);
});

events.onPlayerTick(function(event as PlayerTickEvent) {
	if (event.phase != "START") return;
	val player as IPlayer = event.player;
	if (event.side == "SERVER") {
		if (player.isKeyDownServer(testKeyBinding))
			player.sendChat(
				"Key is down on the server for " +
				player.getPressedTimeServer(testKeyBinding)
			);
	} else {
		if (testKeyBinding.isKeyDown())
			player.sendChat("Key is down on the client.")
	}
});
```

# 中文

## 概念和功能
KeyBinding Tweaker 是一个 CraftTweaker 插件，允许用户使用脚本添加新的按键绑定，并检测其是否被按下。

## 常用类
### ConflictContext（存放 IConflictContext）
#### 概念
(IConflictContext) 指定了按键绑定的使用场景。在指定的使用场景外，按键绑定不会被触发。
#### 导入
```java
import kbtwkr.keybinding.ConflictContext;
```
#### 变量和函数
```scala
/**
在所有使用场景中都可被触发；
**/
val UNIVERSAL: IConflictContext

/**
在没有 GUI 打开时可被触发；
**/
val IN_GAME: IConflictContext

/**
在 GUI 打开时可被触发；
**/
val GUI: IConflictContext
```
### Modifier（存放 IModifier）
#### 概念
(IModifier) 指定了按键绑定的修饰键。
#### 导入
```java
import kbtwkr.keybinding.Modifier;
```
#### 变量和函数
```scala
val CONTROL: IModifier

val SHIFT: IModifier

val ALT: IModifier

/**
没有修饰键；
**/
val NONE: IModifier
```
### KeyBinding
#### 概念
按键绑定类。不同于 Minecraft 中的 KeyBinding 类，这里的 KeyBinding 类在服务端也会被加载。
#### 导入
```java
import kbtwkr.keybinding.KeyBinding;
```
#### 变量和函数
```scala
/**
静态，构造一个按键绑定实例，这个按键绑定的使用情况默认不会被同步到服务端；
descKey 是按键绑定名称的本地化键；
categoryKey 是按键绑定目录名称的本地化键；
keyCode 是主键位的按键代码，可在 kbtwkr.keybinding.Keys 找到按键对应的代码；
**/
def createNormal(
	descKey: string, ctx: IConflictContext,
	mod: IModifier, keyCode: int, categoryKey: string
): KeyBinding

/**
静态，构造一个按键绑定实例，这个按键绑定的使用情况会被同步到服务端；
descKey 是按键绑定名称的本地化键；
categoryKey 是按键绑定目录名称的本地化键；
keyCode 是主键位的按键代码，可在 kbtwkr.keybinding.Keys 找到按键对应的代码；
**/
def createSyncable(
	descKey: string, ctx: IConflictContext,
	mod: IModifier, keyCode: int, categoryKey: string
): KeyBinding

/**
该按键绑定的使用情况是否应被同步到服务端；
**/
def shouldSync(): bool

/**
按键是否被按下（对应原版 KeyBinding#isKeyDown）；
只有在客户端调用是有效的，在服务端调用永远返回 false；
服务端检测按键绑定状态请见 WIKI 后半部分的 IPlayer 扩展类函数；
**/
def isKeyDown(): bool

/**
按键是否被按下（对应原版 KeyBinding#isPressed）；
只有在客户端调用是有效的，在服务端调用永远返回 false；
关于本函数与 isKeyDown 的区别，请见备注；
**/
def isPressed(): bool
```
#### 备注
isKeyDown 和 isPressed 的区别，见 [Diesieben07 的解释](https://forums.minecraftforge.net/topic/88625-reliable-way-to-check-if-a-key-has-been-tapped-once/?do=findComment&comment=413637 "Diesieben07 的解释")

### KeyBindingRegisterEvent
#### 概念
按键绑定注册事件。
#### 导入
```java
import kbtwkr.event.KeyBindingRegisterEvent;
```
#### 变量和函数
```scala
/**
注册一个按键绑定；
**/
def addKeyBinding(binding: KeyBinding): void
```
### EventManager
#### 概念
KeyBindingTweaker 事件管理类；
#### 导入
```java
import kbtwkr.event.EventManager;
```
#### 变量和函数
```scala
/**
静态，获取一个 EventManager 实例；
**/
def getInstance(): EventManager

/**
清除所有事件监听器；
**/
def clear(): void

/**
添加按键绑定注册事件监听器；
**/
def onKeyBindingRegister(event: function<KeyBindingRegisterEvent>): void
```

### Keys
#### 概念
按键代码对照类；
#### 导入
```java
import kbtwkr.keybinding.Keys;
```
#### 变量和函数
```scala
val KEY_NONE: int
val KEY_ESCAPE: int
val KEY_1: int
val KEY_2: int
val KEY_3: int
val KEY_4: int
val KEY_5: int
val KEY_6: int
val KEY_7: int
val KEY_8: int
val KEY_9: int
val KEY_0: int
val KEY_MINUS: int
val KEY_EQUALS: int
val KEY_BACK: int
val KEY_TAB: int
val KEY_Q: int
val KEY_W: int
val KEY_E: int
val KEY_R: int
val KEY_T: int
val KEY_Y: int
val KEY_U: int
val KEY_I: int
val KEY_O: int
val KEY_P: int
val KEY_LBRACKET: int
val KEY_RBRACKET: int
val KEY_RETURN: int
val KEY_LCONTROL: int
val KEY_A: int
val KEY_S: int
val KEY_D: int
val KEY_F: int
val KEY_G: int
val KEY_H: int
val KEY_J: int
val KEY_K: int
val KEY_L: int
val KEY_SEMICOLON: int
val KEY_APOSTROPHE: int
val KEY_GRAVE: int
val KEY_LSHIFT: int
val KEY_BACKSLASH: int
val KEY_Z: int
val KEY_X: int
val KEY_C: int
val KEY_V: int
val KEY_B: int
val KEY_N: int
val KEY_M: int
val KEY_COMMA: int
val KEY_PERIOD: int
val KEY_SLASH: int
val KEY_RSHIFT: int
val KEY_MULTIPLY: int
val KEY_LMENU: int
val KEY_LEFT_ALT: int
val KEY_SPACE: int
val KEY_CAPITAL: int
val KEY_F1: int
val KEY_F2: int
val KEY_F3: int
val KEY_F4: int
val KEY_F5: int
val KEY_F6: int
val KEY_F7: int
val KEY_F8: int
val KEY_F9: int
val KEY_F10: int
val KEY_NUMLOCK: int
val KEY_SCROLL: int
val KEY_NUMPAD7: int
val KEY_NUMPAD8: int
val KEY_NUMPAD9: int
val KEY_SUBTRACT: int
val KEY_NUMPAD4: int
val KEY_NUMPAD5: int
val KEY_NUMPAD6: int
val KEY_ADD: int
val KEY_NUMPAD1: int
val KEY_NUMPAD2: int
val KEY_NUMPAD3: int
val KEY_NUMPAD0: int
val KEY_DECIMAL: int
val KEY_F11: int
val KEY_F12: int
val KEY_F13: int
val KEY_F14: int
val KEY_F15: int
val KEY_F16: int
val KEY_F17: int
val KEY_F18: int
val KEY_KANA: int
val KEY_F19: int
val KEY_CONVERT: int
val KEY_NOCONVERT: int
val KEY_YEN = 0x7D: int
val KEY_NUMPADEQUALS: int
val KEY_CIRCUMFLEX: int
val KEY_AT: int
val KEY_COLON: int
val KEY_UNDERLINE: int
val KEY_KANJI: int
val KEY_STOP: int
val KEY_AX: int: int
val KEY_UNLABELED: int
val KEY_NUMPADENTER: int
val KEY_RCONTROL: int
val KEY_SECTION: int
val KEY_NUMPADCOMMA: int
val KEY_DIVIDE: int
val KEY_SYSRQ: int
val KEY_RMENU: int
val KEY_RIGHT_ALT: int
val KEY_FUNCTION: int
val KEY_PAUSE: int
val KEY_HOME: int
val KEY_UP: int
val KEY_PRIOR: int
val KEY_LEFT: int
val KEY_RIGHT: int
val KEY_END: int
val KEY_DOWN: int
val KEY_NEXT: int
val KEY_INSERT: int
val KEY_DELETE: int
val KEY_CLEAR: int
val KEY_LMETA: int
val KEY_LWIN: int
val KEY_RMETA: int
val KEY_RWIN: int
val KEY_APPS: int
val KEY_POWER: int
val KEY_SLEEP: int
```
## 扩展类
### IPlayer
#### 变量和函数
```scala
/**
获取服务端同步按键绑定被按下的时间；
**/
def getPressedTimeServer(binding: KeyBinding): int

/**
获取服务端同步按键绑定是否被按下；
**/
def isKeyDownServer(binding: KeyBinding): bool
```

## 示例脚本
注册一个本地化键名为“test.key”的服务器同步按键绑定，位于本地化键名为“test.category”的按键绑定目录，按键绑定主键位为 X 键，修饰键为 Shift 键，不限使用场景。
在每个服务端侧玩家刻，若按键绑定被激活，向玩家发送聊天信息，内容为
“Key is down on the server for $按键绑定被激活的刻数”。
在每个客户端侧玩家刻，若按键绑定被激活，向玩家发送聊天信息，内容为
“Key is down on the client.”。
```javascript
import kbtwkr.event.EventManager;
import kbtwkr.event.KeyBindingRegisterEvent;
import kbtwkr.keybinding.KeyBinding;
import kbtwkr.keybinding.ConflictContext;
import kbtwkr.keybinding.Modifier;
import kbtwkr.keybinding.Keys;

import crafttweaker.events.IEventManager;
import crafttweaker.event.PlayerTickEvent;
import crafttweaker.player.IPlayer;

val manager as EventManager = EventManager.getInstance();
val testKeyBinding as KeyBinding = KeyBinding.createSyncable("test.key",
	ConflictContext.UNIVERSAL, Modifier.SHIFT, Keys.KEY_X, "test.category");

manager.onKeyBindingRegister(function(event as KeyBindingRegisterEvent) {
	event.addKeyBinding(testKeyBinding);
});

events.onPlayerTick(function(event as PlayerTickEvent) {
	if (event.phase != "START") return;
	val player as IPlayer = event.player;
	if (event.side == "SERVER") {
		if (player.isKeyDownServer(testKeyBinding))
			player.sendChat(
				"Key is down on the server for " +
				player.getPressedTimeServer(testKeyBinding)
			);
	} else {
		if (testKeyBinding.isKeyDown())
			player.sendChat("Key is down on the client.")
	}
});
```