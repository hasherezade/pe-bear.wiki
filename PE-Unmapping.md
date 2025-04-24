Sometimes you may have a copy of a PE file that has been dumped from a process. That means, it is in a Virtual Format, instead of Raw. In order to further analyze it, you may need to unmap it.
If you open such file with PE-bear, you will get a message informing about the fact that file requires unmapping. 

![](img/unmap/unmap_warning.png)

Further on, you may do it automatically, with the help of a button that you can find under the "Section Headers" tab.

![](img/unmap/unmap_file1.png)

See it in action:

https://github.com/user-attachments/assets/75f79b54-6100-4bd0-97a5-78e605bf6f40

