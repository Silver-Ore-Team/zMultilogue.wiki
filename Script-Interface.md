The script interface is based on the LeGo [Trialogue package](https://github.com/Lehona/LeGo/blob/dev/Trialoge.d), but instead of `TRIA_` prefix we use `zMul_` prefix. This makes it easy to port dialogues from LeGo to zMultilogue.

## Functions

### `zMul_Invite`
Invites Npc to the Multilogue
```cpp
func void zMul_Invite(var C_NPC slf)  {};
```
**Parameters**  
- `var C_NPC slf` - Npc to invite
---
### `zMul_Start`
Starts the Multilogue
```cpp
func void zMul_Start() {};
```
> [!WARNING]
> `zMul_Start` must be placed at the beginning of the function starting the dialogue segment or choice.
---
### `zMul_Next`
Changes talking NPC
```cpp
func void zMul_Next(var C_NPC slf)  {};
```
**Parameters**  
- `var C_NPC slf` - Next talking NPC
---
### `zMul_Finish`
Finishes the Multilogue
```cpp
func void zMul_Finish() {};
```
> [!WARNING]
> When adding choices to dialogue `zMul_Finish` have to be called before `Info_AddChoice`   
> When calling `AI_StopProcessInfos` there is no need to call `zMul_Finish`
---
### `zMul_Wait`
Makes invited NPC's wait for `slf` and each other
```cpp
func void zMul_Wait(var C_NPC slf)  {};
```
**Parameters**  
- `var C_NPC slf` - NPC to wait for
---
### `zMul_Continue`
Continues the Multilogue to the next dialog choice   
Call it instead of `zMul_Finish` if you want to continue the dialog
```cpp
func void zMul_Continue() {};
```
> [!WARNING]
> Since `v0.1.10` this function is deprecated  
> ~~Must be called before `Info_AddChoice`~~
---
### `zMul_AutoTurn`
Enables/disables auto-turning of the NPCs   
`talker`->`hero` and `hero`->`talker`
```cpp
func void zMul_AutoTurn(var int autoTurn) {};
```
**Parameters**  
- `var C_NPC slf` - `1` = enabled, `0` = disabled

## Example
The following example demonstrates how to create a simple multilogue with two NPCs.
```cpp
instance DIA_TEST_ZMUL(C_INFO)
{
	npc         = PC_Thief_NW;
	nr          = 0;
	condition   = DIA_TEST_ZMUL_Condition;
	information = DIA_TEST_ZMUL_Info;
	permanent   = FALSE;
	description = "Multilogue test";
};

FUNC INT DIA_TEST_ZMUL_Condition()
{
	return TRUE;
};

FUNC VOID DIA_TEST_ZMUL_Info()
{
	var C_NPC diego; diego = Hlp_GetNpc(PC_Thief_NW);
	var C_NPC xardas; xardas = Hlp_GetNpc(NONE_100_Xardas);
	zMul_Invite(xardas);
	zMul_Start();
	AI_Output(other, self, "DIA_TEST_ZMUL_15_00"); //I found your gold!
	zMul_Next(diego);
	AI_Output(self, other, "DIA_TEST_ZMUL_11_01"); //Great. Show me.
	zMul_Next(xardas);
	AI_Output(self, other, "DIA_TEST_ZMUL_14_02"); //What gold?
	AI_Output(other, self, "DIA_TEST_ZMUL_15_03"); //None of your business.
	AI_Output(self, other, "DIA_TEST_ZMUL_14_04"); //Okay. I will be in the tower.
	zMul_Next(diego);
	AI_Output(self, other, "DIA_TEST_ZMUL_11_05"); //Give me the gold now.
	zMul_Finish();
};
```