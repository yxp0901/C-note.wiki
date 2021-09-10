# vwsv d 
* sdevsdvdv
1. sdvsdd
> sdvdsvdsdvds
***
sdvdsvdsvdv
### svdsvdsv

`
#include <stdio.h>

int main()
{
	printf("由于美国人固执的使用英制计量单位，习惯用英尺英寸来报身高，所以我们需要对此进行转换。\n"
	"请分别输入身高的英尺和英寸，"
	"如输入\"5 7\"表示5英尺7英寸：");

	int foot;
	double inch;
	scanf("%d %lf",&foot, &inch);
	printf("身高是%f米\n",
			((foot + inch/12)*0.3048)); 
 } 
`