When you run the _/startraffle [count]_ command, it first checks how many arguments you provided. 

```java
if (args.length >= 1) { ... }
```

If you provided 1 or more arguments, it checks if the first argument is numeric or not.

```java
if (isNumeric(args[0])) { ... }
```

```java
private boolean isNumeric(String s) { 
    return s != null && s.matches();
}
```

```java    
public void ToggleParticipation(Player player) {
    if (participatingPlayers.contains(player)) {
        participatingPlayers.remove(player);
        player.sendMessage(config.getString("prefix") + "§7You have §cdisabled §7your raffle participation.");
    }
    else {
        participatingPlayers.add(player);
        player.sendMessage(config.getString("prefix") + "§7You have §aenabled §7your raffle participation.");
    }
}
```