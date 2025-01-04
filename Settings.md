> [!NOTE]  
> This page is accurate as of `Polyconomy v0.4.1`.

This page describes how to use Polyconomy's settings file.

***

# Standard Settings

Apologies, there's nothing here yet.

# Advanced Settings

> [!WARNING]
>
> **ADVANCED USERS ONLY** - there is a reason these settings are hidden by default. 🙂 
>
> A lot of advanced settings don't have the usual 'safety nets' in place to stop bad changes from causing big issues with the economy. For instance, you can make the minimum balance higher than zero, for whatever reason someone might come up with. **Be careful, you can break stuff badly!**

<details>
<summary>ADVANCED USERS ONLY</summary>

**ALL** of the advanced settings are inside the `advanced` part of the settings.yml file which you may need to add in, such as:

  ```yaml
  primary-locale: ...
  primary-currency: ...
  storage: ...

  # vvvvvvvvvvvvvv

  advanced:
    your-advanced-settings: ...

  # ^^^^^^^^^^^^^^

  metadata: ...
  ```

## Minimum Balance

Adjust the minimum balance Polyconomy will allow a player to have. You can effectively allow overdrafts or somehow stop people from spending all of their money by raising it above zero.

**Key:** `minimum-balance`

**Behaviour if unspecified:** Minimum balance of $0.

</details>

***