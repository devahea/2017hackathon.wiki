`	@Test
	public void shouldGenerateTextCorrectly() {
		String regex = "(01[01]{1})-([0-9]{4})-([0-9]{4})";
		Xeger generator = new Xeger(regex);
		for (int i = 0; i < 100; i++) {
			String text = generator.generate();
			System.out.println(text);
			assertTrue(text.matches(regex));
		}
	}
`

`
	@Test
	public void 한글() {
		String regex = "([김이박]{1})([가-힣]{2,3})";
		Xeger generator = new Xeger(regex);
		for (int i = 0; i < 100; i++) {
			String text = generator.generate();
			System.out.println(text);
			assertTrue(text.matches(regex));
		}
	}
`
