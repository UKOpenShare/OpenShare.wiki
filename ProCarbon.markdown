## Transcoder details

1. Hostname: **mondays-window**
2. IP (int/ext)
3. API Port number: ******
4. Local XML JobSubmitFolder: **C:\ProgramData\Rhozet\Carbon Coder\Nexus\JobSubmitFolder**
 * This is used for manually testing the xml payload that can also be sent via the API
5. Nexus Service runs as **./Administrator** 
 * NOTE: if network storage is required for read or write operations then the service will need to run with a user account that has access to these network resources
6. Source folder path for source assets: **C:\media\source**
7. Destination folder path for target transcodes: **C:\media\destination**
8. Saved projects folder path: **C:\media\projects**
 * This contains the native desktop project .pcp files as well as .xml versions of the same files to be used by the API/Manual JobSubmitFolder noted above
9. Job log data path (generated from Carbon Admin): **C:\media\logs**

## Example Transcode XML's
3 Transcode profiles have been created:

1. Low Quality proxy H264 file - H264_640x360_16x9.xml

```
<?xml version="1.0" encoding="utf-8"?>
<cnpsXML ProjectID.DWD="161428257" CreatedByAppVersion="3.24.0">
  <Sources>
    <Module_0 Inpoint.QWD="-1" Outpoint.QWD="-1" Duration.QWD="2390625000" MultiSource.DWD="1">
      <ModuleData>
        <StreamTypeTable StreamSelector_0.DWD="0" StreamType_0.DWD="0" StreamPtr_0.DWD="0" StreamSelector_1.DWD="2" StreamType_1.DWD="0" StreamPtr_1.DWD="0" />
        <SourceModules>
          <MultiSrcModule_0 MultiSource.DWD="0" Filename="C:\media\source\june edit-1080.mov" CreatorMachine="MONDAYS-WINDOW" CreatorUser="Administrator" FullUNCFilename="\\MONDAYS-WINDOW\C$\media\source\june edit-1080.mov">
            <ModuleData VideoCombinedMode_7.DWD="0" VideoTrackMode_7.DWD="0" OpenGopOption.DWD="1" FrameMode_7.DWD="0" AspectRatio.BIN="AQAAAAEAAAA=" PixelAspect_X.DWD="1" PixelAspect_Y.DWD="1" OutputColorSpace_7.DWD="0" UseGridDecoding_7.DWD="0" SpecifyNrOfProcess_7.DWD="4" UseFixedFrameRate_7.DWD="1" FileContainGammaInfo_7.DWD="0" UseGamma_7.DWD="0" SpecifyGamma_7.DBL="2.200000" AudioCombinedMode_7.DWD="1" AudioTrackMode_7.DWD="0" />
          </MultiSrcModule_0>
        </SourceModules>
      </ModuleData>
      <Filter_0 />
      <Filter_1 />
    </Module_0>
  </Sources>
  <Destinations>
    <Module_0 ModuleGUID="{DF227069-514D-4127-BB25-BF31D1E732AA}" PresetGUID="{DF227069-514D-4127-BB25-BF31D1E732AA}">
      <ModuleData CML_P_BaseFileName="%s_H264" CML_P_Path="C:\Users\Administrator\Documents" DestFileUseSource.DWD="1" CML_P_SplitSelection.DWD="0" CML_P_SplitTime.DWD="10" stream.DWD="1" mux_type.DWD="0" trick_mode_type.DWD="0" video_ts_packetization.DWD="1" Multiple_Audio_AUs_packetization.DWD="0" use_constant_rx.DWD="0" PCR_PID.DWD="2064" PMT_PID.DWD="480" VideoPID.DWD="2064" pat_repeat_rate.DWD="0" pcr_repeat_rate.DWD="0" t_std_delay.DWD="0" ts_id.DWD="0" program_number.DWD="1" use_smpte_2038.DWD="0" align_abr.DWD="0" smpte_2038_pid.DWD="4095" moov_at_beginning.DWD="0" add_free_box.DWD="0" free_box_size.DWD="1024" moov_compact_size.DWD="0" MP4_device_compatibility.DWD="0" UsedStreamVideo.DWD="1" Profile.DWD="1" Level.DWD="41" CML_V_SizeX.DWD="640" CML_V_SizeY.DWD="360" FrameRateList.DWD="17" FrameRate.DBL="24.000002" interlace_mode.DWD="2" AspectRatio.BIN="AQAAAAEAAAA=" PixelAspect_X.DWD="1" PixelAspect_Y.DWD="1" AspectRatio.DWD="" use_pixel_aspect.DWD="0" bitrate_mode.DWD="0" number_of_passes.DWD="2" CML_V_BitrateAvg.DWD="2400" CML_V_BitrateMax.DWD="8000" useFrameAccurateDPI.DWD="0" vbv_buffer_size.DWD="0" use_vbr_muxrate.DWD="0" setmuxrate.DWD="0" muxrate.DWD="0" entropy_coding.DWD="1" number_of_slices.DWD="1" mbaff.DWD="0" closed_caption_mode.DWD="0" Active_20_Format_20_Descriptor.DWD="65535" maintain_hrd.DWD="1" enable_noUnderflow.DWD="0" write_timestamps.DWD="1" write_au_delimiters.DWD="1" write_seq_end_code.DWD="0" idr_interval.DWD="60" min_idr_interval.DWD="1" enable_scene_change_detection.DWD="1" idr_frequency.DWD="1" nb_of_search_frames.DWD="4" reordering_delay.DWD="2" use_adaptative_b_frames.DWD="1" b_slice_as_reference.DWD="1" b_slice_pyramid.DWD="1" denoise_strength_y.DWD="0" denoise_strength_c.DWD="0" black_normalization_level.DWD="16" use_weighted_p_mode.DWD="1" use_simple_aquant_strength.DWD="0" aquant_strength_simple.DBL="50.000000" aquant_strength_brightness.DBL="0.000000" aquant_strength_complexity.DBL="0.000000" aquant_strength_contrast.DBL="0.000000" I_2d_frame_20_Beating_20_Reduction.DWD="0" use_deblocking.DWD="1" deblocking_alpha.DBL="-1.000000" deblocking_beta.DBL="-1.000000" use_adaptive_deblocking.DWD="1" chroma_offset.DWD="1" colour_description.DWD="0" search_shape.DWD="1" motion_est_search_mode.DWD="2" fast_decisions.DWD="0" use_fast_multi_ref_me.DWD="0" use_fast_subblock_me.DWD="0" rate_distortion.DWD="1" fast_rate_distortion_opt.DWD="1" Refined_20_Rate_2d_Distortion_20_Motion_20_Detection.DWD="0" use_intra_big.DWD="1" use_intra_8x8.DWD="1" use_intra_4x4.DWD="1" use_inter_big.DWD="1" use_inter_8x8.DWD="1" use_inter_4x4.DWD="1" UseExternalDllEncoder.DWD="0" ExternalDllConfig="" ExternalDllConfig2ndPass="" UsedStreamAudio.DWD="1" NumberOfLanguages.DWD="1" SelectLanguage.DWD="0" AudioCompression.DWD="9" AudioCompressions="9 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2" AudioAc3BufferSize.DWD="0" AudioPID.DWD="2068" AudioPIDs="2068 2069 2070 2071 2072 2073 2074 2075 2076 2077 2078 2079 2080 2081 2082 2083" AudioChannels.DWD="2" AudioChannelList="2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2" AudioBitrate.DWD="384000" AudioBitrates="384000 128000 128000 128000 128000 128000 128000 128000 128000 128000 128000 128000 128000 128000 128000 128000" AudioSampleRate.DWD="48000" AudioSampleSize.DWD="16" AudioLanguage="eng" AudioLanguages="engengengengengengengengengengengengengengengeng" AACUseCRC.DWD="0" aac_format.DWD="0" AudioAC3BandwidthLowpass.DWD="0" AudioAC3BandwidthLowpasses="0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0" AudioAC3LFELowpass.DWD="0" AudioAC3LFELowpasses="0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0" AudioAC3DC.DWD="0" AudioAC3DCs="0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0" AudioAC3SurroundPhase.DWD="0" AudioAC3SurroundPhases="0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0" AudioAC3DigitalDeemphasis.DWD="0" AudioAC3DigitalDeemphasises="0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0" AudioAC3LineMode.DWD="0" AudioAC3LineModes="0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0" AudioAC3RFMode.DWD="0" AudioAC3RFModes="0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0" AudioAC3SurroundAttenuation.DWD="0" AudioAC3SurroundAttenuations="0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0" AudioAC3DialogNormalization.DWD="-27" AudioAC3DialogNormalizations="-27 -27 -27 -27 -27 -27 -27 -27 -27 -27 -27 -27 -27 -27 -27 -27" AudioAC3SurroundMode.DWD="0" AudioAC3SurroundModes="0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0" AudioAC3LtRtCenter.DWD="4" AudioAC3LtRtCenters="4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4" AudioAC3LtRtSurround.DWD="4" AudioAC3LtRtSurrounds="4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4" AudioAC3LoRoCenter.DWD="4" AudioAC3LoRoCenters="4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4" AudioAC3LoRoSurround.DWD="4" AudioAC3LoRoSurrounds="4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4" AudioAC3SurroundExMode.DWD="1" AudioAC3SurroundExModes="1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1" AudioAC3PreferredDownmix.DWD="1" AudioAC3PreferredDownmixes="1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1" AudioAC3BitstreamMode.DWD="0" AudioAC3BitstreamModes="0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0" AudioAC3ProductionInfo.DWD="0" AudioAC3ProductionInfos="0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0" AudioAC3MixLevel.DWD="80" AudioAC3MixLevels="80 80 80 80 80 80 80 80 80 80 80 80 80 80 80 80" AudioAC3RoomType.DWD="0" AudioAC3RoomTypes="0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0" AudioAC3HeadphoneMode.DWD="0" AudioAC3HeadphoneModes="0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0" AudioAC3ADConverterType.DWD="0" AudioAC3ADConverterTypes="0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0" AudioAC3AutoSettings.DWD="0" AudioAC3AutoSettingss="0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0" AudioAC3MultiplexMethod.DWD="0" CML_P_ForcedSplitMinutes.DWD="0" CML_P_SourceSegmentSel.DWD="0" CML_P_SourceSegmentStart.DWD="-1" CML_P_SourceSegmentTime.DWD="-1" CML_P_SourceSegmentStartDbl.DBL="0.000000" CML_P_SourceSegmentTimeDbl.DBL="0.000000" CreatorMachine="MONDAYS-WINDOW" CreatorUser="Administrator" FullUNCPath="\\MONDAYS-WINDOW\C$\Users\Administrator\Documents" />
      <Filter_0 />
      <Filter_1 />
    </Module_0>
  </Destinations>
  <ProjectSettings Stitching.DWD="0">
    <KernelFlags KP_LetterBoxParam.DWD="0" KP_MethodVideoScaleUp.DWD="0" KP_MethodVideoScaleDown.DWD="0" KP_MethodVideoScaleThreads.DWD="0" KP_MethodVideoScaleOptions.DWD="0" KP_Activelinelength704.DWD="0" KP_TCFrameRateMode.DWD="0" KP_FrameRateMode.DWD="2" KP_SpecialMPEGScaling.DWD="1" KP_SpecialDeinterlacing.DWD="1" KP_SpecialD1toDVScaling.DWD="1" KP_RGB2YUV601.DWD="1" KP_YUV2RGB601.DWD="1" KP_AdjustDurationLimit.DWD="5" KP_AdjustDurationEnabled.DWD="1" KP_RestrictQuality.DWD="0" KP_AnamorphicScalingLimit.DWD="50" KP_AnamorphicScalingLimitEnabled.DWD="1" KP_SpecialVBIScaling.DWD="1" KP_DefaultSTLanguage.DWD="28261" KP_DefaultAudioLanguage.DWD="0" KP_ForceInternalMPEGDecoder.DWD="1" KP_SetChapterAtStitch.DWD="0" KP_UseDropFrame.DWD="1" KP_UseMPEGTimeStamp.DWD="0" KP_MaxMediaCut.DWD="5" KP_UseLegacyMPEG.DWD="0" KP_UseLegacyQT.DWD="0" KP_UseNTSCSafeLetterBox.DWD="0" />
  </ProjectSettings>
</cnpsXML>
```

2. SD PAL Broadcast Quality MPEG2 - MPEG2_PS_50mbit_720x576_16x9.xml

```
<?xml version="1.0" encoding="utf-8"?>
<cnpsXML ProjectID.DWD="161428257" CreatedByAppVersion="3.24.0">
  <Sources>
    <Module_0 Inpoint.QWD="-1" Outpoint.QWD="-1" Duration.QWD="2390625000" MultiSource.DWD="1">
      <ModuleData>
        <StreamTypeTable StreamSelector_0.DWD="0" StreamType_0.DWD="0" StreamPtr_0.DWD="0" StreamSelector_1.DWD="2" StreamType_1.DWD="0" StreamPtr_1.DWD="0" />
        <SourceModules>
          <MultiSrcModule_0 MultiSource.DWD="0" Filename="C:\media\source\june edit-720.mov" CreatorMachine="MONDAYS-WINDOW" CreatorUser="Administrator" FullUNCFilename="\\MONDAYS-WINDOW\C$\media\source\june edit-720.mov">
            <ModuleData VideoCombinedMode_7.DWD="0" VideoTrackMode_7.DWD="0" OpenGopOption.DWD="1" FrameMode_7.DWD="0" AspectRatio.BIN="AQAAAAEAAAA=" PixelAspect_X.DWD="1" PixelAspect_Y.DWD="1" OutputColorSpace_7.DWD="0" UseGridDecoding_7.DWD="0" SpecifyNrOfProcess_7.DWD="4" UseFixedFrameRate_7.DWD="1" FileContainGammaInfo_7.DWD="0" UseGamma_7.DWD="0" SpecifyGamma_7.DBL="2.200000" AudioCombinedMode_7.DWD="1" AudioTrackMode_7.DWD="0" />
          </MultiSrcModule_0>
        </SourceModules>
      </ModuleData>
      <Filter_0 />
      <Filter_1 />
    </Module_0>
  </Sources>
  <Destinations>
    <Module_0 ModuleGUID="{A7264AEF-FF57-42E0-BBAD-CCF546CD515F}" PresetGUID="{A7264AEF-FF57-42E0-BBAD-CCF546CD515F}">
      <ModuleData CML_P_BaseFileName="%s_MPEG" CML_P_Path="C:\Users\Administrator\Documents" DestFileUseSource.DWD="1" CML_P_SplitSelection.DWD="0" CML_P_SplitTime.DWD="10" stream_format.DWD="5" hvd_format.DWD="1" dvhs_format.DWD="0" vob_marker_point.DWD="1" vob_chapter_method.DWD="0" vob_chapter_interval.DWD="15" use_dvd_repeat_mode.DWD="0" stream_type.DWD="1" file_extension0="m2p" file_extension1="" video_pid.DWD="0" video_standard.DWD="0" CML_V_SizeX.DWD="720" CML_V_SizeY.DWD="576" frame_rate_code.DWD="3" interlace_mode.DWD="2" aspect_ratio_code.DWD="3" quality_code.DWD="7" bitrate_mode.DWD="2" number_of_passes.DWD="1" bitrate.DWD="15000" max_bitrate.DWD="15000" min_bitrate.DWD="0" ip_quant.DBL="0.800000" reservoir_buffer_size.DWD="1024" expense_buffer_size.DWD="1024" line21_consumer.DWD="2" use_grid_encoder.DWD="0" time_code_type.DWD="1" pcr_pid.DWD="0" pmt_pid.DWD="0" use_fixed_mux_rate.DWD="0" use_constant_rx.DWD="0" transport_rate.DWD="0" pat_interval.DWD="125" pmt_interval.DWD="125" pcr_interval.DWD="37" csps_flag.DWD="1" use_system_info_each_pack.DWD="1" use_buffer_info_each_pack.DWD="0" use_etv_bif.DWD="0" etv_signal_pid.DWD="65535" etv_resource_pid.DWD="65535" use_vbi.DWD="0" en_301_472_pid.DWD="65535" teletext_descriptor="(type=1 lang=fre page=100) (type=2 lang=fre page=889)" use_data_stream_alignment_descriptor.DWD="0" use_std_descriptor.DWD="0" use_multi_aau_pes.DWD="0" profile_level.DWD="3" use_sh_each_gop.DWD="1" vbv_buffer_size.DWD="224" max_gop_frames.DWD="15" max_ip_distance.DWD="-1" use_scene_detection.DWD="1" picture_structure.DWD="1" use_closed_gop.DWD="1" chroma_format.DWD="0" dc_precision.DWD="9" use_strict_gop_bitrate.DWD="0" use_dvd_compatible.DWD="1" use_sequence_display_extension.DWD="0" sde_video_format.DWD="5" sde_color_primaries.DWD="2" sde_transfer_characteristics.DWD="2" sde_matrix_coefficients.DWD="2" sde_display_horizontal_size.DWD="0" sde_display_vertical_size.DWD="0" active_format.DWD="65535" UsedStreamAudio.DWD="1" audio_stream_type.DWD="1" audio_pid.DWD="0" iso_639_descriptor="eng" audio_bitrate.DWD="224000" CML_A_SampleRate.DWD="48000" audio_channels.DWD="3" pcm_channels.DWD="0" pcm_pid.DWD="0" CML_A_SampleSize.DWD="16" audio_has_error_protection.DWD="1" audio_has_copyright_bit.DWD="0" audio_has_original_bit.DWD="0" audio_emphasis.DWD="0" pcm_mux_method.DWD="0" pcm_emphasis.DWD="0" ac3_mux_method.DWD="0" ac3_channels.DWD="2" ac3_bitrate.DWD="10" automatic_gain_ctrl.DWD="1" automatic_gain_ctrl_2.DWD="1" ac3_bandwidth_lowpass_filter.DWD="1" ac3_lfe_lowpass_filter.DWD="0" ac3_5f_dc_filter.DWD="1" ac3_surround_chnl_phase_shift.DWD="1" ac3_digital_deemphasis.DWD="0" ac3_drc_line_mode_profile.DWD="1" ac3_drc_rf_mode_profile.DWD="1" ac3_3db_surround_attenuation.DWD="0" ac3_dialog_normalization.DWD="27" ac3_center_mix.DWD="4" ac3_surround_mix.DWD="4" ac3_dolby_surround_mode.DWD="0" ac3_alt_bitstream.DWD="0" ac3_lo_ro_center_mix_level.DWD="4" ac3_lo_ro_surround_mix_level.DWD="4" ac3_lt_rt_center_mix_level.DWD="4" ac3_lt_rt_surround_mix_level.DWD="4" ac3_dolby_surround_ex_mode.DWD="1" ac3_pref_stereo_downmix_mode.DWD="0" ac3_copyright_protected.DWD="1" ac3_original_bitstream.DWD="1" ac3_bitstream_mode.DWD="0" ac3_production_info.DWD="0" ac3_mix_level.DWD="105" ac3_room_type.DWD="0" ac3_drc_line_mode_2_profile.DWD="1" ac3_drc_rf_mode_2_profile.DWD="1" ac3_headphone_mode.DWD="0" ac3_5f_ad_converter_type.DWD="0" ac3_automatic_settins_profile.DWD="-1" aac_format.DWD="0" use_stream_audio.DWD="0" start_vbv_occupancy.DWD="-1" end_vbv_occupancy.DWD="-1" OptimizeForCombiner.DWD="0" CML_P_ForcedSplitMinutes.DWD="0" CML_P_SourceSegmentSel.DWD="0" CML_P_SourceSegmentStart.DWD="-1" CML_P_SourceSegmentTime.DWD="-1" CML_P_SourceSegmentStartDbl.DBL="0.000000" CML_P_SourceSegmentTimeDbl.DBL="0.000000" CreatorMachine="MONDAYS-WINDOW" CreatorUser="Administrator" FullUNCPath="\\MONDAYS-WINDOW\C$\Users\Administrator\Documents" />
      <Filter_0 />
      <Filter_1 />
    </Module_0>
  </Destinations>
  <ProjectSettings Stitching.DWD="0">
    <KernelFlags KP_LetterBoxParam.DWD="0" KP_MethodVideoScaleUp.DWD="0" KP_MethodVideoScaleDown.DWD="0" KP_MethodVideoScaleThreads.DWD="0" KP_MethodVideoScaleOptions.DWD="0" KP_Activelinelength704.DWD="0" KP_TCFrameRateMode.DWD="0" KP_FrameRateMode.DWD="2" KP_SpecialMPEGScaling.DWD="1" KP_SpecialDeinterlacing.DWD="1" KP_SpecialD1toDVScaling.DWD="1" KP_RGB2YUV601.DWD="1" KP_YUV2RGB601.DWD="1" KP_AdjustDurationLimit.DWD="5" KP_AdjustDurationEnabled.DWD="1" KP_RestrictQuality.DWD="0" KP_AnamorphicScalingLimit.DWD="50" KP_AnamorphicScalingLimitEnabled.DWD="1" KP_SpecialVBIScaling.DWD="1" KP_DefaultSTLanguage.DWD="28261" KP_DefaultAudioLanguage.DWD="0" KP_ForceInternalMPEGDecoder.DWD="1" KP_SetChapterAtStitch.DWD="0" KP_UseDropFrame.DWD="1" KP_UseMPEGTimeStamp.DWD="0" KP_MaxMediaCut.DWD="5" KP_UseLegacyMPEG.DWD="0" KP_UseLegacyQT.DWD="0" KP_UseNTSCSafeLetterBox.DWD="0" />
  </ProjectSettings>
</cnpsXML>
```

3. HD Broadcast Quality XDCAM MXF - XDCAM_HD_1080p.xml

```
<?xml version="1.0" encoding="utf-8"?>
<cnpsXML ProjectID.DWD="161428257" CreatedByAppVersion="3.24.0">
  <Sources>
    <Module_0 Inpoint.QWD="-1" Outpoint.QWD="-1" Duration.QWD="2390625000" MultiSource.DWD="1">
      <ModuleData>
        <StreamTypeTable StreamSelector_0.DWD="0" StreamType_0.DWD="0" StreamPtr_0.DWD="0" StreamSelector_1.DWD="2" StreamType_1.DWD="0" StreamPtr_1.DWD="0" />
        <SourceModules>
          <MultiSrcModule_0 MultiSource.DWD="0" Filename="C:\media\source\june edit-2k.mov" CreatorMachine="MONDAYS-WINDOW" CreatorUser="Administrator" FullUNCFilename="\\MONDAYS-WINDOW\C$\media\source\june edit-2k.mov">
            <ModuleData VideoCombinedMode_7.DWD="0" VideoTrackMode_7.DWD="0" OpenGopOption.DWD="1" FrameMode_7.DWD="0" AspectRatio.BIN="AQAAAAEAAAA=" PixelAspect_X.DWD="1" PixelAspect_Y.DWD="1" OutputColorSpace_7.DWD="0" UseGridDecoding_7.DWD="0" SpecifyNrOfProcess_7.DWD="4" UseFixedFrameRate_7.DWD="1" FileContainGammaInfo_7.DWD="0" UseGamma_7.DWD="0" SpecifyGamma_7.DBL="2.200000" AudioCombinedMode_7.DWD="1" AudioTrackMode_7.DWD="0" />
          </MultiSrcModule_0>
        </SourceModules>
      </ModuleData>
      <Filter_0 />
      <Filter_1 />
    </Module_0>
  </Sources>
  <Destinations>
    <Module_0 ModuleGUID="{B394CA3E-017A-4221-A216-60F7A4BB11F4}" PresetGUID="{B394CA3E-017A-4221-A216-60F7A4BB11F4}">
      <ModuleData CML_P_BaseFileName="%s_MXF" CML_P_Path="C:\Users\Administrator\Documents" DestFileUseSource.DWD="1" mxf_video_standard_compression.DWD="38" aspect_ratio_code.DWD="1" active_format_descriptor.DWD="14" audio_tracks.DWD="8" audio_samplesize.DWD="24" update_footer_partition_offset.DWD="0" create_data_track.DWD="0" profile_level.DWD="12" bitrate.DWD="50000" bitrate_mode.DWD="2" use_closed_gop.DWD="1" dc_precision.DWD="9" quality_code.DWD="8" d10_bitrate.DWD="0" CML_P_ForcedSplitMinutes.DWD="0" CML_P_SourceSegmentSel.DWD="0" CML_P_SourceSegmentStart.DWD="-1" CML_P_SourceSegmentTime.DWD="-1" CML_P_SourceSegmentStartDbl.DBL="0.000000" CML_P_SourceSegmentTimeDbl.DBL="0.000000" CreatorMachine="MONDAYS-WINDOW" CreatorUser="Administrator" FullUNCPath="\\MONDAYS-WINDOW\C$\Users\Administrator\Documents" />
      <Filter_0 />
      <Filter_1 />
    </Module_0>
  </Destinations>
  <ProjectSettings Stitching.DWD="0">
    <KernelFlags KP_LetterBoxParam.DWD="0" KP_MethodVideoScaleUp.DWD="0" KP_MethodVideoScaleDown.DWD="0" KP_MethodVideoScaleThreads.DWD="0" KP_MethodVideoScaleOptions.DWD="0" KP_Activelinelength704.DWD="0" KP_TCFrameRateMode.DWD="0" KP_FrameRateMode.DWD="2" KP_SpecialMPEGScaling.DWD="1" KP_SpecialDeinterlacing.DWD="1" KP_SpecialD1toDVScaling.DWD="1" KP_RGB2YUV601.DWD="1" KP_YUV2RGB601.DWD="1" KP_AdjustDurationLimit.DWD="5" KP_AdjustDurationEnabled.DWD="1" KP_RestrictQuality.DWD="0" KP_AnamorphicScalingLimit.DWD="50" KP_AnamorphicScalingLimitEnabled.DWD="1" KP_SpecialVBIScaling.DWD="1" KP_DefaultSTLanguage.DWD="28261" KP_DefaultAudioLanguage.DWD="0" KP_ForceInternalMPEGDecoder.DWD="1" KP_SetChapterAtStitch.DWD="0" KP_UseDropFrame.DWD="1" KP_UseMPEGTimeStamp.DWD="0" KP_MaxMediaCut.DWD="5" KP_UseLegacyMPEG.DWD="0" KP_UseLegacyQT.DWD="0" KP_UseNTSCSafeLetterBox.DWD="0" />
  </ProjectSettings>
</cnpsXML>
```


