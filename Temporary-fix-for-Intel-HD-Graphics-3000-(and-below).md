If you are using an **Intel HD Graphics GPU from 2011 or older (such as 3000) (on Windows)**, you probably experienced CB crashing on startup from our launcher.

This is a well known issue with **Minecraft running on JRE versions above `8u51`**. Our launcher uses **`JRE 8u111`** by default, thus making it **incompatible with anything below Intel HD Graphics 4000**.

**One of our next launcher updates will fix this issue, but until then, here's a temporary fix:**

1. Download [`JRE 8u51`](https://downloads.offlinecheatbreaker.com/jre/Windows/8u51/jre.zip)
2. Go to `%appdata%\Offline CheatBreaker\jre` and delete all the contents of that folder
3. Extract the contents of the **`jre.zip`** file you download (**in step one**) into the `%appdata%\Offline CheatBreaker\jre` folder
4. Open our launcher and launch CB

If you ever get a new GPU, you should switch back to the original JRE (that came with the launcher) by either reinstalling CB completely, or by downloading [`JRE 8u111`](https://downloads.offlinecheatbreaker.com/jre/Windows/8u111/jre.zip) and following steps 2-4 again.