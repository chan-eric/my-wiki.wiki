private void processIndvInqCdcEvent(final List<String> cdcActivityMessages) {
		final List<Long> srfIdMessageIdLst = new ArrayList<>();
		final List<IndvInqEvent> indvInqCdcEventLst = new ArrayList<>();
		for (final String cdcActivityMessage : cdcActivityMessages) {
			try {
				final IndvInqCdcEvent indvInqRawEvent = jsonObjectMapper.readValue(cdcActivityMessage,
				        IndvInqCdcEvent.class);
						
private ConcurrentKafkaListenerContainerFactory<Object, Object> buildConcurrentKafkaListenerFactory(String consumerType) {
        KafkaConsumerGroupConfig groupConfig = consumerConfig.findKafkaConsumerGroupConfig(consumerType);
        Map<String, Object> properties = consumerConfig.initializeCommonConsumerConfig();
        properties.put(ConsumerConfig.GROUP_ID_CONFIG, groupConfig.getConsumerGroup());
        final ConcurrentKafkaListenerContainerFactory<Object, Object> factory = new ConcurrentKafkaListenerContainerFactory<Object, Object>();
        factory.setConcurrency(groupConfig.getConcurrentConsumerCount());
        factory.setBatchListener(true);
        factory.setConsumerFactory(new DefaultKafkaConsumerFactory<Object, Object>(properties));
        factory.getContainerProperties().setAckMode(AbstractMessageListenerContainer.AckMode.MANUAL);
        // by default spring kafka is configured to send ack on error, disabling it
        factory.getContainerProperties().setAckOnError(false);
        //
        return factory;
    }

/*List<TrdNmLiteEvent> events = messages
                .stream()
                .map(x -> srfEventFactory.parseSrfEvent(x.value(), TrdNmLiteEvent.class))
                .collect(Collectors.toList());*/