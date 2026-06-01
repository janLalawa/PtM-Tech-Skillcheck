## Elements Created for SkillCheck

### Objects and Triggers
- Hidden button `PUZ_GEN_CONST_Button_B_000_bad0a6e1-3d5a-44ca-9cf9-a8c2a5820359`
- `PTM_SkillCheck_Gameplay_TriggerPerceiveButton_13018903-52e8-494d-923b-aa8c4def9618`
- `PTM_SkillCheck_Gameplay_TriggerStart_2cb263c1-d0ab-40c1-b2f2-34e8df8961cb`

### Actors
- Skeletal bouncer actor with custom stats "Rik the Bouncer" `PTM_SkillCheck_Gameplay_TavernBouncerSkeleton_000_da5a445f-1919-4539-95db-2e658693a52b`

### Dialogs
- `PTM_SkillCheck_Gameplay_TavernBouncerSkeletonOutside.lsj`

### Osiris Scripts
- `PTM_SkillCheck_Gameplay_TavernAccess`

### Global Flags
- `PTM_SkillCheck_Gameplay_MetBouncer`
- `PTM_SkillCheck_Gameplay_TavernUnlocked`


## Functionality and Explanation

### Dialog
The player may approach the side door of the tavern and speak with a skeletal bouncer. By convincing him via check that you have a skeleton inside yourself, he will open the door. This works by setting the `PTM_SkillCheck_Gameplay_TavernUnlocked` flag at the end of the successful branch of dialog. The Osiris script will then simply use an IF statement on the global flag to determine if Open() and Unlock() should be called on the side door.

A flag has been added as specified to the start of the dialog to mark that the bouncer has been met.

### Hidden Button
There is a hidden button behind the boxes. This is set off stage via the script when a player passes through a trigger placed on the spawn area. When the player moves within 5 units of the button, a perception check is performed to reveal it.

Pressing the button will use the same script to toggle open and close on the door.

## Known Issues
- The perception check to reveal the button does not have a do once on it. It will continue to trigger multiple times.
- After running through once, you may require a story reload. This may be due to my choice in method for opening the door.
- There is a second greeting which is set to check for the met flag. This does not seem to trigger currently.
- The positions of the camera in the timeline editor are not perfect. This was left early to save time as it was not listed as an actual requirement for the SkillCheck.

> My approach here has been to spend enough time researching myself to learn the major concepts and implement 90% of what is needed. The last parts and the polish likely come down to best practice. In a real world scenario I would jump on a call with someone experienced to learn that initial best practice and ask awkward questions.
>
> This is, in my opinion, in the spirit of the SkillCheck without going overboard while I'm jetlagged, ill, and there's a heatwave in the UK :D

