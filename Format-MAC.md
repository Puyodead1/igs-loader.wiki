`.mac`: the TSG tool's C header for a [[Format TSGROM]] bank, naming its actions. Big5 text, CRLF. Pirate Revenge (`pr/linux/image/**/*.mac`, 117), Gold Captain (1). No game binary reads them.

```
/*
	 <<<< ACTION information file of TSG >>>>
	 action 檔案 : 標題頁.act
	 ID : 256
	 outname : title
	 title : title
	 creator : 無名氏
*/

#define	english	0	/* 背景 */
```

The header gives the tool's source file, the bank's group id (its `ACTINDEX`), the output name, title and author. Each `#define` is `name`, action index, `/* description */`; the names are all `english` in the shipped files, the descriptions say what the action is.

## igs-assets

Format `mac`. → JSON: the header fields (UTF-8) and the defines (name, action, comment).
