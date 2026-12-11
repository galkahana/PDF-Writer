## testing
enable_testing()

# Test files (add new tests here)
create_test_sourcelist (Tests
  PDFWriterTesting.cpp
  AppendAndReplaceURLAnnotations.cpp
  AppendingAndReading.cpp
  AppendPagesTest.cpp
  AppendSpecialPagesTest.cpp
  AppendWithAnnotations.cpp
  BasicModification.cpp
  BoxingBaseTest.cpp
  BufferedOutputStreamTest.cpp
  CIDSetWritingCFF.cpp
  CIDSetWritingTrueType.cpp
  CIDSetWritingTrueType2.cpp
  CFFFileInputTest.cpp
  CFFIndexSanity.cpp
  CFFPrimitiveReaderTest.cpp
  CharStringType1InterpreterTest.cpp
  CharStringType2InterpreterTest.cpp
  ColorEmojiColr.cpp
  ColorEmojiColrV1.cpp
  CopyingAndMergingEmptyPages.cpp
  CustomLogTest.cpp
  DCTDecodeFilterTest.cpp
  DecryptionHelperTest.cpp
  DFontTest.cpp
  EmptyFileTest.cpp
  EmptyPagesPDF.cpp
  EncryptedPDF.cpp
  FlateEncryptionTest.cpp
  FlateObjectDecodeTest.cpp
  FormXObjectTest.cpp
  FreeTypeFaceWrapperTest.cpp
  FreeTypeInitializationTest.cpp
  FreeTypeType1WrapperTest.cpp
  FreeTypeWrapperTest.cpp
  HighLevelContentContext.cpp
  HighLevelImages.cpp
  ImagesAndFormsForwardReferenceTest.cpp
  InputCharStringDecodeStreamTest.cpp
  InputFlateDecodeTester.cpp
  InputImagesAsStreamsTest.cpp
  InputPFBDecodeStreamTest.cpp
  JPEGImageParserTest.cpp
  JpegLibTest.cpp
  JPGImageTest.cpp
  LinksTest.cpp
  LogTest.cpp
  MergePDFPages.cpp
  MergeToPDFForm.cpp
  ModifyingEncryptedFile.cpp
  ModifyingExistingFileContent.cpp
  ObjectStreamNonFirstIndexLengthTest.cpp
  OpenTypeFileInputTest.cpp
  OpenTypePrimitiveReaderTest.cpp
  OpenTypeTest.cpp
  OutputAESEncodeStreamTest.cpp
  OutputFileStreamTest.cpp
  PageModifierTest.cpp
  PageOrderModification.cpp
  ParentCycleSanity.cpp
  ParsePDFWithOwner.cpp
  ParsingBadXref.cpp
  ParsingFaulty.cpp
  PDFCopyingContextTest.cpp
  PDFDateTest.cpp
  PDFDocumentHandlerTest.cpp
  PDFEmbedTest.cpp
  PDFObjectCastTest.cpp
  PDFObjectParserTest.cpp
  PDFParserFuzzSanity.cpp
  PDFParserTest.cpp
  PDFWithPassword.cpp
  PDFWriterTest.cpp
  PFBStreamTest.cpp
  PNGImageTest.cpp
  PredictorWithoutSamplesTest.cpp
  RecryptPDF.cpp
  RefCountTest.cpp
  RotatedPagesPDF.cpp
  SafeParseTest.cpp
  ShutDownRestartTest.cpp
  SimpleContentPageTest.cpp
  SimpleTextUsage.cpp
  TestMeasurementsTest.cpp
  TextUsageBugs.cpp
  TIFFImageHandlerTest.cpp
  TIFFImageTest.cpp
  TiffSpecialsTest.cpp
  TimerTest.cpp
  TrueTypeAnsiWriteBug.cpp
  TrueTypeGlyphDependenciesTest.cpp
  TrueTypeTest.cpp
  TTCTest.cpp
  Type1InputTest.cpp
  Type1PSTokensTest.cpp
  Type1SubrSanity.cpp
  Type1Test.cpp
  UnicodeTextUsage.cpp
  UppercaseSequanceTest.cpp
  WatermarkTest.cpp
  WatermarkWithContextOpacityTest.cpp
  XrefEntryInputTableTest.cpp
  XrefStreamsTest.cpp
)

# add the testing executable
add_executable (PDFWriterTesting     
    ${Tests}

    # and some utilities
    testing/FileURL.cpp
    testing/PosixPath.cpp
    testing/WindowsPath.cpp

    # and test specific additionals
    CFFSyntheticBuilder.cpp
    Type1SyntheticBuilder.cpp
    TIFFSyntheticBuilder.cpp
    PDFComment.cpp
    PDFCommentWriter.cpp
    AnnotationsWriter.cpp
  
)

target_link_libraries (PDFWriterTesting PDFWriter)

# OutputAESEncodeStreamTest.cpp picks OutputAESEncodeStreamSSL/InputAESDecodeStreamSSL
# or OutputAESEncodeStream/InputAESDecodeStream based on USE_OPENSSL_AES, mirroring
# EncryptionHelper::CreateEncryptionWriter. PDFWriter sets USE_OPENSSL_AES PRIVATE so
# we need to re-declare it here too, so the test dispatches to the classes actually linked.
if(USE_OPENSSL_AES)
    target_compile_definitions(PDFWriterTesting PRIVATE USE_OPENSSL_AES=1)
endif()

if(APPLE)
	set(CMAKE_EXE_LINKER_FLAGS "-framework CoreFoundation")
endif(APPLE)

# Add all the ADD_TEST for each test (reusing the create_test_sourcelist list minus the generated executable)
set (TestsToRun ${Tests})
list(REMOVE_AT TestsToRun 0) # removing first item which is PDFWriterTesting. started getting a full path for it, so moved to REMOVE_AT instead of REMOVE_ITEM with the file name
list(REMOVE_ITEM TestsToRun PDFParserFuzzSanity.cpp) # will add tests for this specifically

foreach (test ${TestsToRun})
  get_filename_component (TName ${test} NAME_WE)
  add_test (NAME ${TName} COMMAND PDFWriterTesting ${TName} ${CMAKE_CURRENT_SOURCE_DIR}/Materials ${CMAKE_BINARY_DIR}/Testing/Output)
endforeach ()

# fuzz test errors specific
file(GLOB fuzztestfiles ${CMAKE_CURRENT_SOURCE_DIR}/Materials/fuzzing/errors/*)
foreach (fuzztestfile ${fuzztestfiles})
    get_filename_component (TName ${fuzztestfile} NAME)
    add_test (NAME FuzzTest_${TName} COMMAND PDFWriterTesting PDFParserFuzzSanity ${CMAKE_CURRENT_SOURCE_DIR}/Materials ${CMAKE_BINARY_DIR}/Testing/Output ${fuzztestfile} FuzzTest_${TName}.txt)
endforeach ()

# fuzz testing with fuzzing harness
# Each harness is a separate libFuzzer entry point targeting one parser/decoder surface.
# Source files are named <Subject>FuzzingHarness.cpp and live next to this CMakeLists.
# Instrumentation (-fsanitize=fuzzer-no-link,address) is applied globally in the
# top-level CMakeLists.txt so PDFWriter and bundled deps are instrumented too;
# here we only add the runtime-link flag (-fsanitize=fuzzer) to the harness
# binaries themselves so they pull in libFuzzer's main + dispatch.
if(BUILD_FUZZING_HARNESS)
    set(FUZZING_HARNESSES
        PDFParserFuzzingHarness
        JPEGImageParserFuzzingHarness
        InputFlateDecodeStreamFuzzingHarness
        InputLZWDecodeStreamFuzzingHarness
        InputAESDecodeStreamFuzzingHarness
        OpenTypeFileInputFuzzingHarness
        CFFFileInputFuzzingHarness
    )
    if(NOT PDFHUMMUS_NO_TIFF)
        list(APPEND FUZZING_HARNESSES TIFFImageHandlerFuzzingHarness)
    endif()
    foreach(harness ${FUZZING_HARNESSES})
        add_executable(${harness} ${harness}.cpp)
        target_link_libraries(${harness} PDFWriter)
        target_link_options(${harness} PRIVATE -fsanitize=fuzzer -fuse-ld=lld)
    endforeach()
    # The AES harness picks InputAESDecodeStreamSSL or InputAESDecodeStream
    # based on USE_OPENSSL_AES, mirroring DecryptionHelper. PDFWriter sets
    # USE_OPENSSL_AES PRIVATE so we need to re-declare it on the harness
    # target so the harness's TU dispatches to the class actually linked.
    if(USE_OPENSSL_AES)
        target_compile_definitions(InputAESDecodeStreamFuzzingHarness PRIVATE USE_OPENSSL_AES=1)
    endif()
endif()


# create temp dir for output files
set (TmpOutputDir ${CMAKE_BINARY_DIR}/Testing/Output)

file(MAKE_DIRECTORY  ${TmpOutputDir})

# pdfWriterCheck: target for running the tests via ctest. using depends to make sure project+deps are build, and also that the tmp output folder is clear of
# materials from previous runs by recreating it. [note that the two CMAKE_COMMAND steps are ran using COMMAND. this is done to make sure they run 
# sequentially]
add_custom_target(pdfWriterCheck
  COMMAND ${CMAKE_COMMAND} -E rm -r -f ${TmpOutputDir}
  COMMAND ${CMAKE_COMMAND} -E make_directory ${TmpOutputDir}
  COMMAND ${CMAKE_CTEST_COMMAND} -C $<CONFIG>
  DEPENDS PDFWriterTesting
)