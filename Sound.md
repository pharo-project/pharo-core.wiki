# Setup
Load PharoSound from the Pharo Project Catalog

# Beep

## The Pharo Way
```smalltalk
SoundSystem soundEnabled: true.
SoundSystem current beep
```

## Another Way (Mac-only)
`LibC system: 'osascript -e "beep"'.`

## Ways not to produce a Beep (work in the Shell, but not in Pharo)

- `LibC system: '/usr/bin/tput bel'.`
- `LibC system: 'printf "\a"'.`