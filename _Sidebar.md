[Home](https://github.com/osirisOfGit/BG3_Automatic_Inventory_Manager/wiki)

[API Information](https://github.com/osirisOfGit/BG3_Automatic_Inventory_Manager/wiki/API#api-information)

# QuickStart Guides
- [Introduction]()
- [Understanding Terms used in the Guides]()

## Guides
- [1: I only want AIM to handle Camp Supplies, Books, and Gold](Quickstart-Guide-1.md)
- [2: I want to use the default preset, but only for Weapons and Equipment]()
- [3: I want to understand why my healing potions got distributed the way they were]()
- [4: I want AIM's Defaults for Healing Potions, but I never want it to sort Greater Healing Potions for me]()
- [5: I want Javelins to go to my Wizard if nobody else has a Javelin equipped, in their inventory, or is Proficient with it, reusing AIM's defaults]()
- [6 (Future Guide): I want all Healing Potions to go to Karlach, only using AIM's defaults if she isn't in my party]()
- [7 (Future Guide): I want all Healing Items to go to my melee classes, without using any of AIM's defaults]()

# Configurations
- [Available Configurations](Configurations.md#available-configurations)
- [Presets](Configurations#presets)
  - [Customizing Presets](Configurations#preset-customization)
    - [Customizing Which and How Presets are Loaded](Configurations#customizing-preset-loading)
  - [Adding Custom Presets](Configurations#adding-custom-presets)
- [Blacklisting Items and Containers](Configurations#blacklisting-items)
- [Entity Property Recorder](Configurations#entity-property-recorder)

# Customizing AIM through ItemFilters
- [ItemFilterMaps](Customizing-AIM's-Behavior#itemfiltermaps)
  - [Creating Custom ItemFilterMaps](Customizing-AIM's-Behavior#creating-custom-itemfiltermaps)
- [ItemFilters](Customizing-AIM's-Behavior#itemfilters)
  - [CompareFilters](Customizing-AIM's-Behavior#compare-filters)
    - [TargetStat](Customizing-AIM's-Behavior#targetstat)
      - [Customizing how STACK_AMOUNT filters are calculated](Customizing-AIM's-Behavior#customizing-how-stack_amount-is-calculated)
  - [TargetFilters](Customizing-AIM's-Behavior#targetfilters)
    - [RespectEligibility](Customizing-AIM's-Behavior#respecteligibility)
  - [PreFilters](Customizing-AIM's-Behavior#prefilters)
