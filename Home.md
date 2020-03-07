# Welcome to the Commander wiki!

Commander API:


***

## Constructor and update

[Commander()](https://github.com/CreativeRobotics/Commander/wiki/Commander())

[begin()](https://github.com/CreativeRobotics/Commander/wiki/Begin())

[update()](https://github.com/CreativeRobotics/Commander/wiki/update())


***

## Configuration

Commander is highly configurable and included methods of extracting the configuration settings from one Commander object and applying them to another.

Additional configuration methods relating specifically to the stream objects Commander is attached to can be found in the Stream objects section.

[setBuffer()](https://github.com/CreativeRobotics/Commander/wiki/setBuffer())

[printCommandPrompt()](https://github.com/CreativeRobotics/Commander/wiki/printCommandPrompt())

[setCommentChar()](https://github.com/CreativeRobotics/Commander/wiki/setCommentChar())

[setReloadChar()](https://github.com/CreativeRobotics/Commander/wiki/setReloadChar())

[setEndOfLineChar()](https://github.com/CreativeRobotics/Commander/wiki/setEndOfLineChar())

[setPromptChar()](https://github.com/CreativeRobotics/Commander/wiki/setPromptChar())

[echo()](https://github.com/CreativeRobotics/Commander/wiki/echo())

[printComments()](https://github.com/CreativeRobotics/Commander/wiki/printComments())

[echoToAlt()](https://github.com/CreativeRobotics/Commander/wiki/echoToAlt())

[copyRepyAlt()](https://github.com/CreativeRobotics/Commander/wiki/copyRepyAlt())

[commandProcessor()](https://github.com/CreativeRobotics/Commander/wiki/commandProcessor())

[stripCR()](https://github.com/CreativeRobotics/Commander/wiki/stripCR())

[multiCommander()](https://github.com/CreativeRobotics/Commander/wiki/multiCommander())

[errorMessages()](https://github.com/CreativeRobotics/Commander/wiki/errorMessages())

[commandPrompt()](https://github.com/CreativeRobotics/Commander/wiki/commandPrompt())

[showHelp()](https://github.com/CreativeRobotics/Commander/wiki/showHelp())

[internalCommands()](https://github.com/CreativeRobotics/Commander/wiki/internalCommands())

[showInternalCommands()](https://github.com/CreativeRobotics/Commander/wiki/showInternalCommands())

[getSettings()](https://github.com/CreativeRobotics/Commander/wiki/getSettings())

[setSettings()](https://github.com/CreativeRobotics/Commander/wiki/setSettings())

[getPortSettings()](https://github.com/CreativeRobotics/Commander/wiki/getPortSettings())

[setPortSettings()](https://github.com/CreativeRobotics/Commander/wiki/setPortSettings())

[printDiagnostics()](https://github.com/CreativeRobotics/Commander/wiki/printDiagnostics())

[autoChain()](https://github.com/CreativeRobotics/Commander/wiki/autoChain())

[autoChainErrors()](https://github.com/CreativeRobotics/Commander/wiki/autoChainErrors())

[setPrintDelay()](https://github.com/CreativeRobotics/Commander/wiki/setPrintDelay())

[getPrintDelay()](https://github.com/CreativeRobotics/Commander/wiki/getPrintDelay())

[printDelay()](https://github.com/CreativeRobotics/Commander/wiki/printDelay())

[setDelimiters()](https://github.com/CreativeRobotics/Commander/wiki/setDelimiters())

[getDelimiters()](https://github.com/CreativeRobotics/Commander/wiki/getDelimiters())

[addDelimiter()](https://github.com/CreativeRobotics/Commander/wiki/addDelimiter())


***

## Payload processing

These methods can be used to query and extract items from the payload. The payload is anything that is found in the buffer after a command has been identified. The command will always be at the start of the buffer and the payload comes after it. The payload can be processed as discrete 'items' and each item is defined as a group of characters that have a delimiter at each end, or a delimiter at the start and an end of line at the end. The exception is when characters are enclosed with quote marks.

Here is an example payload:

Hi my name is bill

It contains five items, so the method countItems() will return 5.

Here is another payload example:

Hi my "name is bill"

This contains three items because the last three words are enclosed in quotes, so countItems() will return 3.

Commander has several methods for extracting payload items and it uses an internal variable to keep track of where it is in the buffer so that repeated calls to these methods can be used to extract items in sequence.

If autochain is enabled, unprocessed parts of the payload will be reloaded as a new command line and then processed when update() is next called. This allows multiple commands and their payloads to be 'chained' together on a single line. Automatic chaining can be surpressed for specific user commands by calling the unchain() method at the end of the command handler. You can also invoke command chaining when autochain is disabled by calling chain() at the end of specific command handlers.

Chaining of internal commands will only work when autochain is enabled.

[countItems()](https://github.com/CreativeRobotics/Commander/wiki/countItems())

[getReadIndex()](https://github.com/CreativeRobotics/Commander/wiki/getReadIndex())

[rewind()](https://github.com/CreativeRobotics/Commander/wiki/rewind())

[containsTrue()](https://github.com/CreativeRobotics/Commander/wiki/containsTrue())

[containsFalse()](https://github.com/CreativeRobotics/Commander/wiki/containsFalse())

[containsOn()](https://github.com/CreativeRobotics/Commander/wiki/containsOn())

[containsOff()](https://github.com/CreativeRobotics/Commander/wiki/containsOff())

[hasPayload()](https://github.com/CreativeRobotics/Commander/wiki/hasPayload())

[getPayload()](https://github.com/CreativeRobotics/Commander/wiki/getPayload())

[getPayloadString()](https://github.com/CreativeRobotics/Commander/wiki/getPayloadString())

[getInt()](https://github.com/CreativeRobotics/Commander/wiki/getInt())

[getFloat()](https://github.com/CreativeRobotics/Commander/wiki/getFloat())

[getDouble()](https://github.com/CreativeRobotics/Commander/wiki/getDouble())

[getString()](https://github.com/CreativeRobotics/Commander/wiki/getString())

[chain()](https://github.com/CreativeRobotics/Commander/wiki/chain())

[unchain()](https://github.com/CreativeRobotics/Commander/wiki/unchain())


***
## Print methods

Commander has a set of print methods which, when called, invoke the same methods for whatever outgoing Stream object is attached to the Commander object. These print methods should always be used within command handler functions to ensure that the command list and its handlers can work transparently with any Stream object. This way the same command list can serve a USB serial port, a Bluetooth SSP connection, and a hardware UART serial port, and all responses to commands sent from any of those streams will be sent back to the stream that the command came from.

Commander also uses some internal checks to apply prefix and postfix formatting where user sp0ecified tect is applied at the start and end of any line. It relies on the user of its own print methods to correctly apply formatting.

[println()](https://github.com/CreativeRobotics/Commander/wiki/println())

[print()](https://github.com/CreativeRobotics/Commander/wiki/print())

[write()](https://github.com/CreativeRobotics/Commander/wiki/write())


***

## Prefix and Postfix methods

[setPrefix(String prfx)](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[startPrefix()](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[setPostfix(String pofx)](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[startFormatting()](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[setAutoFormat(bool state)](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[getAutoFormat()](https://github.com/CreativeRobotics/Commander/wiki/tbd)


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

## Help system

[getCommandListLength()](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[getCommandItem(uint16_t commandItem)](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[getInternalCommandLength()](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[getInternalCommandItem(uint8_t internalItem)](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[printCommandList()](https://github.com/CreativeRobotics/Commander/wiki/tbd)

[printCommanderVersion()](https://github.com/CreativeRobotics/Commander/wiki/tbd)
