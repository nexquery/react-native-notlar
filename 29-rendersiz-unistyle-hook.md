Çoklu tema yapmada ve değer ayarlamada render dışında bir kez tanımlayıp, render içinde kullanılabilir fonksiyon
```tsx
const UniSvgIcon = withUnistyles(SvgIcon, (theme, rt) => ({
    size: rt.breakpoint === 'buyukTablet' ? 22 : 20,
}));
```
