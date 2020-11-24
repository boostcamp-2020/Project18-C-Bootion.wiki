```text
enum BlockType {
	Text,
	Heading1,
	Heading2,
	Heading3,
	BulletedList,
	NumberedList,
	ToggleList,
	Quote,
	Page,
	Grid,
	...
}

interface Block {
	id: string,
	type: BlockType,
	value: string,
	children: Array<Block>,
	option: any
}

interface Page {
	id: string,
	title: string,
	blocks: Array<Block>
}
```