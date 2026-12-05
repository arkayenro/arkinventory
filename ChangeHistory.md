# 3.12.17 Alpha 6 (05-DEC-2026)
 - fixed - issue with warbank tabs having new tab ids
 - updated - (retail) toc to 12.1.7

# 3.12.17 Alpha 5 (29-NOV-2026)
 - fixed - (forever) issue with restack for items that can go into more than one reagent type bag
 - fixed - (forever) issue with bank using id -2
 
# 3.12.17 Alpha 4 (28-NOV-2026)
 - fixed - (forever) issue with auction scanning
 - fixed - (forever) game mode now used as realm name
 - fixed - (forever) issue with initial bank bag
 - fixed - issue with accounts data not refreshing in config options

# 3.12.17 Alpha 3 (21-NOV-2026)
 - fixed - (forever) included guild bank workaround
 - fixed - (forever) keyring location id

# 3.12.17 Alpha 2 (08-NOV-2026)
 - fixed - issue with shared media registration when the file does not exist
 - fixed - (forever) issue with bank moneyframe
 
# 3.12.17 Alpha 1 (07-NOV-2026)
 - fixed - issue with paragon alerts not generating for renown factions
 - fixed - issue with empty slot border colour config options
 - fixed - (forever) issue with empty slot border colour when a non-generic reagent type bag is in the reagent bag slot
 - fixed - (forever) issue with restack when a non-generic reagent type bag is in the reagent bag slot
 - changed - LDB currency menu options are now coloured differently between only one of text or tooltip (blue), or both (green), so that its easier to see which ones have been partially enabled

# known issues post 11.2
 - without reagent or profession bags in the bank a restack wont transfer new stacks of reageants or profession items - potential workaround will be to look for tabs that have been assigned 'reagents' and treat those the same way the reagent bank was previously

# known issues
 - some default frames (vendor/merchant at minimum) that would normally open via the PlayerInteractionFrameManager no longer open if you are in combat, you just get an addon error.  there is currently no workaround.
 - items with an active cooldown dont allow comparison tooltips to generate
 - cooldowns no longer start automatically.  you can close/open the bag to get them to show (if you enable that option).  all of the cooldown events ACTIONBAR_UPDATE_COOLDOWN, BAG_UPDATE_COOLDOWN, PET_BAR_UPDATE_COOLDOWN, SPELL_UPDATE_COOLDOWN, appear to trigger off other players as well, but do not provide any indication whether the event was triggered by you or them, so cooldowns will trigger window refreshes fairly constantly when you are around large numbers of players.  even limiting it to one update per second generated too much lag, especially in massive groups.
 - caged pets in the guild bank show up as caged pets, not the pet itself
 - the first time you click on a hyperlink in chat it wont show the item counts


# to do
 - double check all categories show/hide for the right clients
 - restack disable - maybe change this to require a modifier key instead of a straight disable?  might be easier to shift/alt/ctrl click on it than turning it on/off and its not like youll accidentally do it (which is why the disable was added)
 - backpack tokens to scroll when max width reached on second line
 - extend the categoryset actions to individual items for additional granular control.
 - add action; move (bank to bag, bag to bank, bag to vault, vault to bag)
 - add actions to items
 - allow multiple actions on a category / item
 - secure action button for toybox (and keyring)
