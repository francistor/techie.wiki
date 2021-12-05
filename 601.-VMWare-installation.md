After CTRL-0, add ignoreHeadless=TRUE

```
https://www.geekdecoder.com/how-to-customize-esxi-install-with-realtek-drivers/
```

To make the change permanent, enable SSH in the console, and execute

```
esxcfg-advcfg -k TRUE ignoreHeadless
```

