# Lab 09 - Configure and test self-service password reset

**Time:** about 15 minutes · **Licence:** Microsoft Entra ID P1 or higher · **Role:** Authentication Policy Administrator or higher

## Scenario

The helpdesk spends too much time resetting passwords. Roll out self-service password reset (SSPR) to a pilot group first, test it as a pilot user, then check what happens for someone outside the group.

## Before you start

- Demo users **Alex Wilber**, **Allan Deyoung** and **Bianca Pisani** in the pilot group, and **Grady Archie** outside it.
- Allan needs a phone with Microsoft Authenticator for the test.

## Exercise 1 - Create the pilot group

1. Sign in to the **Microsoft Entra admin center** (`https://entra.microsoft.com`).
2. Go to **Entra ID > Groups > All groups** and select **New group**.
3. Create it with these settings, then select **Create**:

   | Setting | Value |
   |---|---|
   | Group type | Security |
   | Group name | `SSPR-Pilot` |
   | Description | `Pilot users for self-service password reset` |
   | Membership type | Assigned |
   | Members | Alex Wilber, Allan Deyoung, Bianca Pisani |

## Exercise 2 - Turn on SSPR for the pilot group

1. Go to **Entra ID > Password reset > Properties**.
2. Under **Self service password reset enabled**, select **Selected**.
3. Select the group link (or **No groups selected** if none is set), pick **SSPR-Pilot** and choose **Select**. Only one group can be chosen here; nested groups inside it are supported.
4. Select **Save**.
5. Open **Authentication methods** (under Password reset). Set **Number of methods required to reset** to **2** and select **Save**.
6. Open **Registration**. Set **Require users to register when signing in** to **Yes**, set **Number of days before users are asked to reconfirm their authentication information** to **180**, and select **Save**.
7. Open **Notifications**. Set **Notify users on password resets?** and **Notify all admins when other admins reset their password?** to **Yes**, and select **Save**.
8. Optional: open **Customization**, set **Customize helpdesk link** to **Yes**, and enter your helpdesk email or URL.

## Exercise 3 - Register as Allan

1. Open an InPrivate window and go to `https://aka.ms/ssprsetup`.
2. Sign in as `AllanD@<tenant>.onmicrosoft.com`. Change the password if prompted, and note the new one.
3. Follow the prompts to add Microsoft Authenticator (scan the QR code) and a second method, such as a phone number.
4. When the methods are listed, select **Looks good** and close the window.

Allan is now registered for both SSPR and MFA. Both use the same combined registration.

## Exercise 4 - Reset Allan's password

1. Open a new InPrivate window and go to `https://aka.ms/sspr`.
2. Enter Allan's user name and the characters from the picture, then select **Next**.
3. Complete the two verification steps (Authenticator, then the second method).
4. Enter and confirm a new password, then finish.
5. Sign in as Allan with the new password to confirm it works. Allan also gets an email saying the password was reset.

## Exercise 5 - Try someone outside the group

1. In a new InPrivate window, go to `https://aka.ms/sspr` and enter **Grady Archie**'s user name.
2. Grady isn't in SSPR-Pilot, so he's told to contact his administrator instead of being offered a reset.

## Check it worked

1. Allan's reset in Exercise 4 worked and he can sign in with the new password.
2. Grady was told to contact his administrator in Exercise 5.
3. **Entra ID > Password reset > Audit logs** shows Allan's registration and reset.

## Clean up

Leave SSPR on for the pilot group if you're doing the next labs. To turn it off: **Entra ID > Password reset > Properties**, select **None**, **Save**. Don't turn it off if you plan to set up password writeback later.

## Gotchas

- **Admins are different.** SSPR is on for administrator accounts by default and always needs two methods, whatever you set here. Test with a non-admin user.
- If the list of methods under Password reset looks different from older screenshots, that's the September 2025 change. Check **Entra ID > Authentication methods** for which methods are actually allowed.
- Changes can take a few minutes to apply. If Allan isn't offered a reset straight away, wait and retry.

## Sources

- [Tutorial: Enable self-service password reset](https://learn.microsoft.com/entra/identity/authentication/tutorial-enable-sspr)
