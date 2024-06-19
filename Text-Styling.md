* Create font resource directory
* add downloaded font in the directory
* make sure the font file names donot have '-'. and all the text are in lower case. "_" can be used

```
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        val fontFamily =    FontFamily(
            Font(R.font.play_write_es_thin, FontWeight.Thin),
            Font(R.font.play_write_es_light, FontWeight.Light),
            Font(R.font.play_write_es_extra_light, FontWeight.ExtraLight),
            Font(R.font.play_write_es_regular, FontWeight.Normal),
        )

        setContent {
            Box(
                modifier = Modifier
                    .fillMaxSize()
                    .background(color = Color(0xFF101010))
            ) {
                Text(
                    text = buildAnnotatedString {
                        withStyle(
                            style = SpanStyle(
                                color = Color.Green,
                                fontSize = 50.sp
                            )
                        ){
                            append("J")
                        }
                        append("etpack")
                        withStyle(
                            style = SpanStyle(
                                color = Color.Green,
                                fontSize = 50.sp
                            )
                        ){
                            append("C")
                        }
                        append("ompose")
                                                },
                    color = Color.White,
                    fontSize = 30.sp,
                    fontFamily = fontFamily,
                    fontWeight = FontWeight.Bold,
                    fontStyle = FontStyle.Italic,
                    textAlign =  TextAlign.Center,
                    textDecoration = TextDecoration.Underline
                )

            }

        }
    }
}

```