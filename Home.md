# Welcome to the Commander wiki!

Commander API:


***

## Constructor and update

[Commander()](https://github.com/CreativeRobotics/Commander/wiki/Commander())

[begin()](https://github.com/CreativeRobotics/Commander/wiki/Begin())

[update()](https://github.com/CreativeRobotics/Commander/wiki/update())


***

## Configuration

[setBuffer()](https://github.com/CreativeRobotics/Commander/wiki/setBuffer())

[printCommandPrompt()](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[setCommentChar(char cmtChar)](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[setReloadChar(char reloadChar)](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[setEndOfLineChar(char eol)](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[setPromptChar(char eol)](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[setDelimiters(char eol)](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[echo(bool sState)](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[printComments(bool cState)](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[echoToAlt(bool sState)](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[copyRepyAlt(bool sState)](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[commandProcessor(bool state)](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[commandProcessor()](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[stripCR(bool sState)](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[stripCR()](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[multiCommander(bool enable)](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[multiCommander()](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[errorMessages(bool state)](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[errorMessages()](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[commandPrompt(bool state)](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[commandPrompt()](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[showHelp(bool state)](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[showHelp()](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[internalCommands(bool state)](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[internalCommands()](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[showInternalCommands(bool state)](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[showInternalCommands()](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[cmdSettings_t getSettings()](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[setSettings(cmdSettings_t newSet)](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[portSettings_t getPortSettings()](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[setPortSettings(portSettings_t newPorts)](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[printDiagnostics()](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[autoChain(bool state)](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[autoChain()](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[autoChainErrors(bool state)](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[autoChainErrors()](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[setPrintDelay(uint8_t dTime)](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[getPrintDelay()](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[setDelimiters(String myDelims)](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[getDelimiters()](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[addDelimiter(char newDelim)](https://github.com/CreativeRobotics/Commander/wiki/tbd)


***

## Payload processing

[containsTrue()](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[containsFalse()](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[containsOn()](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[containsOff()](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[hasPayload()](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[getPayload()](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[getPayloadString()](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[getInt(iType &myIvar)](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[getFloat(float &myFloat)](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[getDouble(double &myDouble)](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[getString(String &myString)](https://github.com/CreativeRobotics/Commander/wiki/tbd)


***
## Print methods

[println()](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[print(printType printableVariable)](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[print(printType printableVariable, int fmt)](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[println(printType printableVariable)](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[println(printType printableVariable, int fmt)](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[write(printType printableVariable)](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[write(printType printableVariable, int length)](https://github.com/CreativeRobotics/Commander/wiki/tbd)


***

## Locking

Commander can be locked and unlocked. If an optional passphrase is set then it must be used to unlock the command system.

There are two lock levels, soft or hard. A soft lock allows internal commands to be used and will print help data. A hard lock prevents all internal commands except the unlock command. HARD_LOCK and SOFT_LOCK are defined as macros for true and false.

[setPassPhrase(String& phrase)](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[printPassPhrase()](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[lock()](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[unlock()](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[setLockType(bool hlState)](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[isLocked()](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[getLockType()](https://github.com/CreativeRobotics/Commander/wiki/tbd)


***

## Reloading the buffer

[feed(Commander& Cmdr)](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[feedString(String newString)](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[loadString(String newString)](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[endLine()](https://github.com/CreativeRobotics/Commander/wiki/tbd)


***

## Switching between command lists

[attachCommands(const commandList_t *commands, uint32_t size)](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[transfer(Commander& Cmdr)](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[transferTo(const commandList_t *commands, uint32_t size, String newName)](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[transferBack(const commandList_t *commands, uint32_t size, String newName)](https://github.com/CreativeRobotics/Commander/wiki/tbd)


***

## File streaming and number commands

[startStream()](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[stopStream()](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[setStream(bool streamState)](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[isStreaming()](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[attachSpecialHandler(cmdHandler handler)](https://github.com/CreativeRobotics/Commander/wiki/tbd)


***

## Stream objects

[attachOutputPort(Stream *oPort)](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[getOutputPort()](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[attachAltPort(Stream *aPort)](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[getAltPort()](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[attachInputPort(Stream *iPort)](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[getInputPort()](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[deleteAltPort()](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[attachDefaultHandler(cmdHandler handler)](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[setStreamType(streamType_t newType)](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[getStreamType()](https://github.com/CreativeRobotics/Commander/wiki/tbd)


***

## Quick set and get system

[quickSetHelp()](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[quickSet(String cmd, int& var)](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[quickSet(String cmd, float& var)](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[quickSet(String cmd, double& var)](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[quickGet(String cmd, int var)](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[quickGet(String cmd, float var)](https://github.com/CreativeRobotics/Commander/wiki/tbd)


***

## Prefix and Postfix methods

[setPrefix(String prfx)](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[startPrefix()](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[setPostfix(String pofx)](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[startFormatting()](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[setAutoFormat(bool state)](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[getAutoFormat()](https://github.com/CreativeRobotics/Commander/wiki/tbd)


***

## Help system

[getCommandListLength()](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[getCommandItem(uint16_t commandItem)](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[getInternalCommandLength()](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[getInternalCommandItem(uint8_t internalItem)](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[printCommandList()](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[printCommanderVersion()](https://github.com/CreativeRobotics/Commander/wiki/tbd)